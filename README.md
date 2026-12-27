<!-- SLauncher release landing -->
# SLauncher 공개 배포

SLauncher와 Dashbord의 Windows 설치 파일 및 업데이트를 제공하는 저장소입니다.

- [SLauncher v0.2.7 Windows x64 설치판](https://github.com/SeoS4090/SLauncher/releases/download/slauncher%2Fv0.2.7/SLauncher-Setup-0.2.7.exe)
- [SLauncher v0.2.7 Windows x64 포터블판](https://github.com/SeoS4090/SLauncher/releases/download/slauncher%2Fv0.2.7/SLauncher-Portable-0.2.7.exe)
- [Dashbord Windows 설치 파일](https://github.com/SeoS4090/SLauncher/releases/latest)
- [Dashbord 확장 위젯](extensions/README.md)

SLauncher 설치본은 현재 코드 서명 없이 배포합니다. 런처에서 Dashbord 본체와 공식 확장 위젯을 설치하고 자동 업데이트할 수 있습니다.

---

<div align="center">

# 🧩 Dashbord

**나만의 윈도우 데스크톱 대시보드 위젯 앱**

시계·달력·날씨·출퇴근·미디어·블루투스·주식/코인/환율·Claude 사용량·게임 정보까지,
바탕화면에 **Rainmeter 스타일로 떠 있는 위젯**으로 모아 봅니다.

<br>

[![release](https://img.shields.io/github/v/release/SeoS4090/SLauncher?style=flat-square&color=6d28d9&label=release)](https://github.com/SeoS4090/SLauncher/releases/latest)
[![downloads](https://img.shields.io/github/downloads/SeoS4090/SLauncher/total?style=flat-square&color=059669&label=downloads)](https://github.com/SeoS4090/SLauncher/releases)
![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?style=flat-square&logo=windows&logoColor=white)
![Tauri 2](https://img.shields.io/badge/Tauri-2-24C8DB?style=flat-square&logo=tauri&logoColor=white)

</div>

---

## 설치와 첫 실행

1. [최신 Windows 릴리스](https://github.com/SeoS4090/SLauncher/releases/latest)의 **Assets**에서 x64 설치본을 받으세요. 일반 설치에는 `-setup.exe`를, MSI가 필요한 환경에서는 `.msi`를 선택하세요.
2. 설치 후 트레이의 Dashbord 아이콘을 더블클릭해 **설정 › 위젯**을 엽니다.
3. 위젯을 개별 창으로 띄우거나 **대시보드**에 타일로 모으세요. 자주 쓰는 배치는 프리셋으로 저장할 수 있습니다.

설치 경고, 편집 모드와 앱 내 업데이트 방법은 [설치 및 시작](guide/설치-및-시작.md)에서 확인하세요.

## 위젯 카탈로그

v1.7.8에는 위젯 39종이 있습니다. 아래 링크에서 카테고리별 전체 목록과 필요한 연동을 확인할 수 있습니다.

| 카테고리 | 주요 위젯과 기능 |
|---|---|
| [LIFE · 생활 23종](guide/위젯-카탈로그.md#life) | 달력과 통합 일정, 출퇴근·휴가 정산, 메모함, 디지털·아날로그·플립 시계, 무선 배터리 알림, 미디어 제어 |
| [GAME · 게임 9종](guide/위젯-카탈로그.md#game) | Steam 할인·가격 비교·업데이트·접속자·출시 일정, 무료 배포 게임, 치지직·드롭스, Tarkov |
| [DEV · 개발 7종](guide/위젯-카탈로그.md#dev) | Claude 사용량, Codex 계정 한도·리셋, GitHub 트렌딩·즐겨찾기, Jira 칸반, Hacker News, 시스템 상태 |

## 📖 문서

| 문서 | 내용 |
|---|---|
| 🚀 **[설치 및 시작](guide/설치-및-시작.md)** | 다운로드·설치·5분 시작 가이드·기본 사용법(편집 모드·단축키·대시보드·트레이) |
| 🧩 **[위젯 카탈로그](guide/위젯-카탈로그.md)** | LIFE·GAME·DEV 전체 위젯과 각자 필요한 연동 |
| 🔌 **[연동 설정](guide/연동-설정.md)** | 공공데이터포털 · Google 캘린더 · Jira · 웹 로그인 · Claude 기록 · Codex 계정 한도 |
| 🔒 **[데이터 저장](guide/데이터-저장.md)** | 무엇이 어디에 저장되는지 · 개인정보 · 보안 |
| ❓ **[FAQ / 문제 해결](guide/FAQ.md)** | 자주 묻는 질문과 해결 방법 |
| **[설치판 CLI](guide/설치-및-시작.md#powershell에서-설치판-조작)** | PowerShell에서 위젯 상태 조회·설정·배치·표시 변경 |
| **[개발용 CLI](docs/process/Dev-Setup.md#control-the-running-app)** | PowerShell에서 실행 중인 앱의 위젯 설정·배치·표시 변경 |

---

## 배포

Windows 설치본과 앱 업데이트용 파일은 [공개 릴리스](https://github.com/SeoS4090/SLauncher/releases)에서 배포합니다. 버전별 변경 사항은 각 릴리스의 본문에서 확인할 수 있습니다.

SLauncher 게임·프로그램의 ZIP 게시, 공개 카탈로그 등록 및 릴리즈 노트 작성 절차는 [배포 규약](AGENTS.md)에 있습니다.

---

<div align="center">
<sub>Dashbord · Windows 데스크톱 위젯 대시보드 · 1인 개인 프로젝트</sub>
</div>

## 서드파티 위젯 (v1.8.2 이상)

설정 → 위젯 설치에서 `.dashwidget.zip`을 설치하면 위젯 목록에 해당 앱의 이름으로 표시됩니다. SDK 규약4와 공통 서비스 상태/제어/재시작을 지원하며 기존 SDK1~3 패키지도 사용할 수 있습니다. [확장 앱 다운로드](https://github.com/SeoS4090/SLauncher/blob/main/extensions/README.md)에서 앱별 최소 본체 버전을 확인하세요. Discord 컨트롤러0.1.1은 본체1.8.2 이상과 별도 Node.js 봇 프로그램이 필요합니다.
