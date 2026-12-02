# 씬메이커 (SceneMaker) 내려받기

씬메이커 설치 파일(Windows·안드로이드)과 업데이트 파일을 내려받는 곳이에요. 소스 코드는 여기에 없어요.

## 내려받기

### ⬇️ [Windows 설치 파일 받기 (SceneMaker-Setup.exe, 약 21MB)](https://github.com/soundwavekor/scenemaker-download/releases/latest/download/SceneMaker-Setup.exe)

- [업데이트 패치 받기 (SceneMaker-Update.smpatch)](https://github.com/soundwavekor/scenemaker-download/releases/latest/download/SceneMaker-Update.smpatch) · [업데이트 적용기 받기 (SceneMaker-Update-Apply.exe)](https://github.com/soundwavekor/scenemaker-download/releases/latest/download/SceneMaker-Update-Apply.exe)
- [안드로이드 앱 등 모든 파일 보기 (최신 Releases)](https://github.com/soundwavekor/scenemaker-download/releases/latest)

설치 파일은 크기가 커서 저장소 파일 목록에는 없고 **Releases**에 올라가 있어요. 위 링크를 누르면 항상 최신 버전을 받아요.

| 파일 | 설명 |
|---|---|
| `SceneMaker-Setup.exe` | 설치 파일 (처음 설치할 때, 약 21MB) |
| `SceneMaker-Update.smpatch` | 업데이트 패치 (이미 씬메이커를 설치한 PC용) |
| `SceneMaker-Update-Apply.exe` | 업데이트 적용기 — 한 번 실행하면 이후 `.smpatch`를 두 번 눌러 업데이트 |
| `apply-update.cmd` | 패치를 넣어 주는 파일 (예전 방식) |
| `scenemaker-android-*.apk` | 안드로이드 휴대폰 앱 (Android 10 이상) |

## 처음 설치하는 법 (Windows 10·11)
`SceneMaker-Setup.exe`를 받아 실행하세요.
내장 배경음악은 설치 파일 크기를 줄이려고 **처음 들을 때 인터넷에서 받아요**(곡당 1~2초). 한 번 받은 곡은 인터넷 없이도 써요. 자동 자막·군말 자르기에 쓰는 음성 인식 모델(190MB)도 처음 쓸 때 한 번 받아요.

처음 실행할 때 아래 경고가 뜰 수 있어요. 아래 순서대로 누르면 설치돼요.

### ⚠️ 경고 창이 뜨면 (정상이에요)

씬메이커는 개인이 만든 프로그램이라 유료 "코드 서명 인증서"가 없어요. 그래서 Windows와 브라우저가 "모르는 게시자"라고 경고해요. 바이러스가 있다는 뜻은 아니에요.

**1. 브라우저(Edge·Chrome)에서 다운로드를 막을 때**
- Edge: 다운로드 목록의 파일 옆 **⋯ → 유지 → 자세히 표시 → 그래도 계속** 을 누르세요.
- Chrome: 다운로드 목록에서 **⋮ → 다운로드(계속)** 를 누르세요.

**2. "Windows의 PC 보호" 파란 창이 뜰 때**

```
┌─────────────────────────────────────────────┐
│  Windows의 PC 보호                           │
│                                             │
│  Microsoft Defender SmartScreen에서 인식할 수 │
│  없는 앱의 시작을 차단했습니다. ...            │
│                                             │
│  추가 정보   ← ① 이 글자를 누르세요            │
│                                             │
│                        [ 실행 안 함 ]        │
└─────────────────────────────────────────────┘
                     ↓
│  앱: SceneMaker-Setup.exe                   │
│  게시자: 알 수 없는 게시자                     │
│               [ 실행 ] ← ② 새로 생긴 단추      │
```

1. 창 가운데의 **추가 정보** 글자를 누르세요. 단추가 아니라 밑줄 글자예요.
2. 아래에 새로 생긴 **실행** 단추를 누르세요.

`SceneMaker-Update-Apply.exe`(업데이트 적용기)도 처음 실행할 때 같은 창이 뜰 수 있어요. 방법은 같아요.

> 받은 파일이 진짜인지 걱정되면 이 페이지의 링크(github.com/soundwavekor/scenemaker-download)로만 받으세요. 다른 곳에서 받은 파일은 실행하지 마세요.

## 안드로이드 휴대폰에 설치하는 법
1. 휴대폰에서 Releases의 `scenemaker-android-*.apk`를 받아요.
2. 받은 파일을 눌러 설치해요. "출처를 알 수 없는 앱" 안내가 나오면 **설정 → 이 출처 허용**을 켜고 다시 설치하세요.
3. 예전 버전이 깔려 있으면 그 위에 그대로 설치하면 돼요(만든 프로젝트는 남아요).

## 업데이트 하는 법
새 버전이 나오면 씬메이커 오른쪽 아래에 알림이 떠요(v2026.12.1.8부터). 도움말(❓) 창의 🔄 업데이트 확인으로 직접 볼 수도 있어요.
**v2026.12.2.1 이후 설치 파일로 설치했다면** `SceneMaker-Update.smpatch`만 받아 **두 번 누르면** 끝이에요(적용기가 함께 설치돼 있어요).

그보다 예전에 설치했다면:
1. `SceneMaker-Update.smpatch`와 `SceneMaker-Update-Apply.exe`를 받아요.
2. `SceneMaker-Update-Apply.exe`를 한 번 실행하세요. 같은 폴더의 패치를 바로 적용하고, 이후로는 `.smpatch` 파일을 **두 번 누르기만** 하면 업데이트돼요.
3. 씬메이커를 껐다가 다시 켜면 적용돼요. (제목 줄에 '업데이트 적용됨'이 보이면 성공)

예전 방식: `SceneMaker-Update.smpatch`와 `apply-update.cmd`를 같은 폴더에 받아 `apply-update.cmd`를 실행해도 돼요.

직접 넣으려면 `SceneMaker-Update.smpatch`를 `%LOCALAPPDATA%\SceneMaker\app.smpatch` 이름으로 복사하면 돼요.

> 패치는 씬메이커가 이미 설치된 PC에서만 동작해요. 설치 파일로 새로 설치했다면 그 버전의 패치는 따로 넣지 않아도 돼요.
