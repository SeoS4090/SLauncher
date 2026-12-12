# SLauncher 작업 규약

## 배포 스킬

배포 작업을 시작할 때 요청에 해당하는 스킬을 읽는다. 클라이언트가 `.agents/skills`를 자동으로 찾지 못해도 아래 링크를 사용한다.

| 작업 | 스킬 또는 절차 |
| --- | --- |
| Windows 게임·프로그램 ZIP 준비, 공개 릴리즈, 루트 카탈로그 신규 등록·업데이트, 설치·실행 검증 | [SLauncher 카탈로그 배포](.agents/skills/publish-slauncher-catalog/SKILL.md) |
| SLauncher 게임·프로그램의 사용자용 릴리즈 노트 작성·수정 | [SLauncher 릴리즈 노트 작성](.agents/skills/write-slauncher-release-notes/SKILL.md) |
| SLauncher 본체와 Dashbord 본체·확장 프로그램의 배포 경로 확인 | [공용 배포 저장소 안내](README.md) |

게임을 빌드할 때는 해당 소스 프로젝트의 `AGENTS.md`에 연결된 빌드·배포 스킬도 읽는다.
