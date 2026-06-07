# TigerCapture

TigerCapture는 Windows용 화면 캡처 및 영상 편집 프로그램입니다.

스크린샷, GIF, MP4 녹화부터 컷 편집, 속도 조절, 색보정, 오디오 편집,
자막, 텍스트 애니메이션, 내보내기까지 한 앱 안에서 이어서 작업할 수
있도록 만든 캡처 스튜디오입니다.

English: TigerCapture is a Windows screen-capture and creative video editor for
screenshots, GIFs, MP4 recording, color grading, audio work, captions, and
timeline-based editing.

## Download

최신 Windows 설치 파일:

[Download TigerCapture-Setup-1.4.2.exe](https://github.com/kuoungseok/tigercapture-releases/releases/download/v1.4.2/TigerCapture-Setup-1.4.2.exe)

또는 [최신 릴리스 페이지](https://github.com/kuoungseok/tigercapture-releases/releases/latest)에서 받을 수 있습니다.

중요: 아래 Assets 영역의 `.exe` 설치 파일을 받으세요. GitHub가 자동으로
표시하는 `Source code` 파일은 설치 파일이 아닙니다.

## TigerCapture로 할 수 있는 일

### 화면 캡처

- 스크린샷, GIF, MP4 화면 녹화
- 앱 사용법, 버그 리포트, 게임 장면, 튜토리얼, 짧은 클립 제작
- 캡처 후 바로 확인하고 편집한 뒤 내보내기

### 영상 편집

- 타임라인 기반 컷 편집
- 자르기, 분할, 재배치, 내보내기
- 슬로모션, 빠른 재생, 속도 램프 편집
- 페이드, 줌, 마스크, 블러, 필터, 시각 효과 적용

### 색보정과 룩 만들기

- DaVinci 스타일 색보정 컨트롤
- 밝기, 대비, 채도, 그림자, 미드톤, 하이라이트 조정
- 노드 기반 비파괴 색보정 및 효과 체인

### 오디오 편집

- 오디오 트랙 편집 및 믹싱
- EQ, 다이내믹스, 효과, 피치, 속도, 리버스, 페이드, 볼륨 자동화
- 영상과 오디오를 함께 다듬어 내보내기

### 자막과 텍스트

- 자막 트랙 추가
- 키네틱 타이포그래피와 애니메이션 텍스트
- 튜토리얼, 숏폼, 뮤직비디오 스타일 클립 제작에 활용

### 프로젝트 작업 흐름

- 프로젝트 저장 및 다시 열기
- 미디어, 타임라인, 색보정, 오디오, 자막, 내보내기 설정을 함께 관리
- 단순 녹화기가 아니라 캡처부터 편집까지 이어지는 작업 공간

## 장점

- 캡처, 편집, 색보정, 오디오, 자막, 내보내기를 한 앱에서 처리
- 짧은 클립과 실용적인 영상 작업에 맞춘 빠른 흐름
- 전문 편집기를 열기엔 부담스러운 작은 작업을 빠르게 마무리
- UI 데모, 버그 리포트, 제품 프리뷰, 게임 클립, 튜토리얼, 숏폼 제작에 적합
- 일반 사용자 설치 방식: 보통 관리자 권한 없이 설치 가능

## Requirements

- Windows 10 또는 Windows 11, 64-bit
- 부드러운 프리뷰와 무거운 영상 편집에는 NVIDIA GPU 권장
- 녹화 파일과 내보내기 파일을 저장할 디스크 공간

## Install

1. `TigerCapture-Setup-1.4.2.exe`를 다운로드합니다.
2. 설치 파일을 실행합니다.
3. Windows에서 알 수 없는 게시자 경고가 나오면 `추가 정보` -> `실행`을 선택합니다.
4. 시작 메뉴 또는 바탕화면 바로가기에서 TigerCapture를 실행합니다.

기존 TigerCapture 위에 덮어 설치할 수 있습니다. 설정과 저장된 프로젝트는
유지됩니다.

## Current Release

Version: `1.4.2`

이 릴리스는 설치본 시작 오류 수정을 다시 배포한 안정 버전입니다. 오디오/스코프
UI가 시작할 때 필요한 Python 표준 라이브러리를 설치본에 포함합니다.

- `pydoc`
- `unittest`
- `unittest.mock`

설치 후 실행 시 `No module named 'pydoc'` 오류를 본 적이 있다면 이 버전을
설치하세요.

SHA256:

`8D1C252EBB3766C82EA3D3FFAB2B88D6B3A8EE9D59C825B3793BE23B985E0110`

## Source Code

이 저장소는 TigerCapture 공개 다운로드 페이지입니다. 개발용 비공개 소스
저장소는 별도로 관리되며 이곳에 게시되지 않습니다.

이 페이지에는 사용자용 릴리스 파일만 제공합니다.
