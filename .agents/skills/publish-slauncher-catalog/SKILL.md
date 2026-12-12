---
name: publish-slauncher-catalog
description: Windows 게임이나 프로그램을 SLauncher 공개 라이브러리에 등록하거나 업데이트한다. 배포 ZIP 준비, SHA-256 검증, GitHub Release 게시, 루트 catalog.json 갱신, Windows 설치·실행 확인에 사용한다.
---

# SLauncher 공개 카탈로그 배포

이 절차의 대상은 공용 저장소 `SeoS4090/SLauncher`의 `main` 루트 `catalog.json`에 등록하는 Windows 게임과 프로그램이다. SLauncher 본체는 `slauncher/latest.yml`, Dashbord 본체는 GitHub Releases의 **Latest**, Dashbord 확장 프로그램은 `extensions/catalog.json`을 통해 배포한다.

## 배포 준비

1. 대상 앱, 소스 작업본 또는 커밋, 버전, Windows 빌드 방식, 요청 범위(준비 또는 공개)를 확인한다. 공개 카탈로그의 현재 버전과 태그를 조회한다. 업데이트는 같은 `id`와 이전 `releases`를 유지하고 공개된 최신 버전보다 높은 버전을 사용한다. 태그와 ZIP 파일명에 앱과 버전을 넣는다. 예를 들어 `monster-village/v0.1.0`과 `MonsterVillage-0.1.0-win64.zip`을 사용한다.
2. Windows 배포 빌드의 EXE와 함께 실행하는 데 필요한 데이터 폴더, 런타임 DLL, 해당 배포에 필요한 저작권 고지를 묶는다. ZIP에 저장하는 경로는 `/`를 사용한다. `package.entry`는 ZIP 루트 기준의 정확한 `.exe` 경로다. 압축을 풀어 실행할 수 있는 구성을 유지하고 소스 프로젝트, 테스트 저장 데이터, 디버그 전용 산출물은 배포 파일에서 제외한다. 앱 저장 경로는 Windows 사용자 데이터 폴더 또는 런처가 전달하는 `SLAUNCHER_DATA_DIR`을 사용한다. 설치 폴더는 업데이트와 삭제 시 교체된다.
3. 최종 ZIP의 SHA-256을 `Get-FileHash -LiteralPath $zip -Algorithm SHA256`으로 계산한다. [릴리즈 노트 작성](../write-slauncher-release-notes/SKILL.md)을 읽고 카탈로그와 GitHub용 노트를 만든다. 배포 전에 ZIP을 임시 폴더에 풀고 실행을 확인한다. 런처 소스에 접근할 수 있으면 별도 프로필의 로컬 검증용 하니스에 후보 카탈로그와 ZIP 응답을 제공해 실제 목록 파서(`src/catalog.cjs`)와 설치·실행 경로(`src/library.cjs`)를 거친다. 업데이트 검증에는 직전 공개판에서의 버전 전환과 저장 데이터 확인을 포함한다.

## 카탈로그 반영과 공개

1. 공개 저장소의 최신 `main`에서 카탈로그를 읽는다. 루트 파일이 없는 첫 배포에는 [카탈로그 예제](../../../catalog.example.json)의 구조를 사용한다. 파일이 있으면 해당 `apps` 항목만 추가하거나 수정한다. 다른 앱과 릴리즈 이력을 보존하며 UTF-8 BOM 없이 저장한다.
2. `schemaVersion`은 `1`, `category`는 게임이면 `game`, 프로그램이면 `utility`로 설정한다. `package`에는 같은 저장소의 `https://github.com/SeoS4090/SLauncher/releases/download/…` 아래 ZIP 주소, `sha256`, `entry`를 쓴다. `releases`에는 새 버전을 추가한다. 런처는 `releases`에서 가장 높은 SemVer를 표시하고, 단일 `package`를 그 버전에 설치하므로 두 값이 같은 빌드를 가리켜야 한다. 배너를 쓰면 `main`의 WebP, PNG 또는 JPEG 상대 경로를 지정한다. 한 장은 최대 2 MiB이며 전체 배너 합계는 최대 12 MiB다. 필드의 검사 기준은 런처 소스의 `src/catalog.cjs`에 있다.
3. 공개 배포가 요청된 경우 ZIP을 `SeoS4090/SLauncher`의 GitHub Release에 업로드한다. 초안에서 업로드된 파일명, 크기와 SHA-256을 확인하고 릴리즈를 공개한다. GitHub CLI로 만들거나 공개할 때 `--latest=false`를 사용해 공용 저장소의 **Latest**를 Dashbord 본체용으로 유지한다. 공개 테스트로 표시하려면 `--prerelease`를 쓸 수 있다. 카탈로그에 올라간 버전은 GitHub의 프리릴리즈 표시와 관계없이 런처 설치·업데이트 대상이다.
4. 로그인 없이 최종 ZIP을 받을 수 있음을 확인한 뒤 `main`에 카탈로그를 반영한다. 배너 파일을 추가하는 경우 같은 변경에 포함한다. 배포 저장소와 소스 작업본이 별개라면 대상 저장소를 지정해 작업한다. 쓰기 직전 `main`과 비교하고, 반영하는 동안 다른 변경이 들어오면 최신 파일을 다시 읽어 대상 항목을 합친다. 빌드와 검증만 요청받았다면 로컬 결과물과 확인 범위를 전달한다.

GitHub CLI를 사용할 때 `$tag`, `$zip`, `$title`, `$notesFile`에 준비한 값과 경로를 넣는다. 업로드한 파일을 확인한 뒤 두 번째 명령으로 공개한다.

```powershell
gh release create $tag $zip --repo SeoS4090/SLauncher --draft --latest=false --title $title --notes-file $notesFile
gh release edit $tag --repo SeoS4090/SLauncher --draft=false --latest=false
```

## 공개 후 확인

- [공개 카탈로그 기본 주소](https://raw.githubusercontent.com/SeoS4090/SLauncher/main/catalog.json)에서 `id`, 버전, 다운로드 URL, SHA-256과 릴리즈 노트를 확인한다. 커밋 고정 주소와 기본 주소가 잠시 다르면 기본 주소의 캐시 반영을 확인한다.
- 별도 Windows 런처 프로필에서 **업데이트 확인**을 누른다. 앱 상세의 버전과 릴리즈 노트, 공개 ZIP 다운로드, 런처의 SHA-256 검증, 설치 및 실행을 확인한다. 업데이트는 설치된 이전 버전에서 새 버전으로 전환되는지 확인한다. 테스트 프로필이나 설정을 조정할 수 있으면 다른 앱의 자동 업데이트를 끈다.
- 배포된 ZIP을 수정해야 할 경우 새 버전과 새 태그로 발행한다. 런처는 SemVer가 더 낮은 버전으로 자동 강등하지 않는다. 릴리즈 링크와 설치 경로를 제공하고, 확인한 범위와 남은 항목을 구체적으로 기록한다.
