# TigerCapture

TigerCapture is a Windows screen-capture studio and creative video editor.

It brings screenshots, GIF capture, MP4 recording, timeline editing, speed
control, color grading, audio editing, captions, animated text, and export into
one compact workflow.

Korean: TigerCapture는 Windows용 화면 캡처 및 영상 편집 프로그램입니다.
스크린샷, GIF, MP4 녹화부터 편집, 색보정, 오디오, 자막, 내보내기까지 한
앱 안에서 이어서 작업할 수 있습니다.

## Download

Download the latest Windows installer:

[Download TigerCapture-Setup-1.4.2.exe](https://github.com/kuoungseok/tigercapture-releases/releases/download/v1.4.2/TigerCapture-Setup-1.4.2.exe)

You can also visit the [latest release page](https://github.com/kuoungseok/tigercapture-releases/releases/latest).

Important: download the `.exe` installer from the Assets section. GitHub also
shows automatic `Source code` archives, but those are not the app installer.

한국어: 일반 사용자는 Assets 영역의 `TigerCapture-Setup-1.4.2.exe`만 받으면
됩니다. `Source code` 파일은 설치 파일이 아닙니다.

## What TigerCapture Can Do

### Screen Capture

- Capture screenshots, GIFs, and MP4 videos on Windows.
- Record app demos, bug reports, gameplay moments, tutorials, and short clips.
- Review, edit, and export without leaving the app.

한국어: 스크린샷, GIF, MP4 화면 녹화가 가능하며, 캡처 후 바로 확인하고
편집한 뒤 내보낼 수 있습니다.

### Video Editing

- Edit captured clips on a timeline.
- Split, cut, rearrange, and export edited video.
- Use slow motion, fast motion, and speed-ramp style edits.
- Add fades, zooms, masks, blur, filters, and visual effects.

한국어: 타임라인에서 자르기, 분할, 재배치, 속도 조절, 페이드, 줌, 마스크,
블러, 필터 등을 적용할 수 있습니다.

### Color and Look

- Use DaVinci-style color grading controls.
- Adjust brightness, contrast, saturation, shadows, midtones, and highlights.
- Build non-destructive node-based color and effect chains.

한국어: DaVinci 스타일 색보정 컨트롤과 노드 기반 비파괴 효과 체인을 사용할
수 있습니다.

### Audio

- Edit and mix audio tracks.
- Use EQ, dynamics, effects, pitch, speed, reverse, fades, and volume automation.
- Export videos with the audio mix included.

한국어: 오디오 트랙 편집, 믹싱, EQ, 다이내믹스, 피치, 속도, 리버스, 페이드,
볼륨 자동화를 지원합니다.

### Text and Captions

- Add subtitles and caption tracks.
- Use kinetic typography and animated text.
- Make tutorial, short-form, music-video style, and emphasis clips easier to
  understand.

한국어: 자막과 키네틱 타이포그래피를 추가해 튜토리얼, 숏폼, 뮤직비디오 스타일
클립을 만들 수 있습니다.

### Project Workflow

- Save and reopen project files.
- Keep media, timeline edits, color work, audio edits, captions, and export
  settings together.
- Use TigerCapture as a capture-to-edit workspace, not just a one-shot recorder.

한국어: 프로젝트 저장/불러오기를 지원하며 미디어, 타임라인, 색보정, 오디오,
자막, 내보내기 설정을 함께 관리할 수 있습니다.

## Strengths

- Capture, edit, color grade, mix audio, caption, and export in one app.
- Designed for practical short-form video work.
- Faster than opening a full professional editor for small captured clips.
- Good fit for UI demos, bug reports, product previews, game clips, tutorials,
  social video, and creator workflows.
- User-level install: admin rights are usually not required.

한국어: 캡처부터 편집과 내보내기까지 한 앱에서 처리할 수 있고, 짧은 클립과
실용적인 영상 작업에 적합합니다.

## Requirements

- Windows 10 or Windows 11, 64-bit
- NVIDIA GPU recommended for smoother preview and heavier video editing
- Disk space for captured videos and exported files

한국어: Windows 10/11 64-bit가 필요하며, 무거운 편집에는 NVIDIA GPU를
권장합니다.

## Install

1. Download `TigerCapture-Setup-1.4.2.exe`.
2. Run the installer.
3. If Windows shows an unknown-publisher warning, choose `More info` and then
   `Run anyway`.
4. Launch TigerCapture from the Start menu or desktop shortcut.

You can install over an older TigerCapture version. Existing settings and saved
projects are preserved.

한국어: 설치 파일을 실행하고, Windows 보안 경고가 나오면 `추가 정보` 후
`실행`을 선택하세요. 기존 버전 위에 덮어 설치할 수 있습니다.

## Current Release

Version: `1.4.2`

This release reissues the startup-crash fix with a clean public installer page.
It includes Python standard-library modules required by the audio/scopes UI:

- `pydoc`
- `unittest`
- `unittest.mock`

If you saw an installed-app startup error such as `No module named 'pydoc'`,
install this version.

한국어: 설치 후 실행 시 `No module named 'pydoc'` 오류를 본 적이 있다면 이
버전을 설치하세요.

SHA256:

`8D1C252EBB3766C82EA3D3FFAB2B88D6B3A8EE9D59C825B3793BE23B985E0110`

## Source Code

This repository is the public download page for TigerCapture releases. The
private development source repository is separate and is not published here.

Only user-facing release files are provided on this page.

한국어: 이 저장소는 공개 다운로드 페이지입니다. 개발용 비공개 소스 저장소는
별도로 관리되며 이곳에 게시되지 않습니다.
