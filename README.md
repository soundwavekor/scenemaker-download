# 씬메이커 (SceneMaker) 내려받기

씬메이커 설치 파일(Windows·안드로이드)과 업데이트 파일을 내려받는 곳이에요. 소스 코드는 여기에 없어요.

## 내려받기

### ⬇️ [Windows 설치 파일 받기 (SceneMaker-Setup.exe, 약 490MB)](https://github.com/soundwavekor/scenemaker-download/releases/latest/download/SceneMaker-Setup.exe)

- [업데이트 패치 받기 (SceneMaker-Update.smpatch)](https://github.com/soundwavekor/scenemaker-download/releases/latest/download/SceneMaker-Update.smpatch) · [업데이트 적용기 받기 (SceneMaker-Update-Apply.exe)](https://github.com/soundwavekor/scenemaker-download/releases/latest/download/SceneMaker-Update-Apply.exe)
- [안드로이드 앱 등 모든 파일 보기 (최신 Releases)](https://github.com/soundwavekor/scenemaker-download/releases/latest)

설치 파일은 크기가 커서 저장소 파일 목록에는 없고 **Releases**에 올라가 있어요. 위 링크를 누르면 항상 최신 버전을 받아요.

| 파일 | 설명 |
|---|---|
| `SceneMaker-Setup.exe` | 설치 파일 (처음 설치할 때, 약 490MB) |
| `SceneMaker-Update.smpatch` | 업데이트 패치 (이미 씬메이커를 설치한 PC용) |
| `SceneMaker-Update-Apply.exe` | 업데이트 적용기 — 한 번 실행하면 이후 `.smpatch`를 두 번 눌러 업데이트 |
| `apply-update.cmd` | 패치를 넣어 주는 파일 (예전 방식) |
| `scenemaker-android-*.apk` | 안드로이드 휴대폰 앱 (Android 10 이상) |

## 처음 설치하는 법 (Windows 10·11)
`SceneMaker-Setup.exe`를 받아 실행하세요.
Windows가 "PC 보호" 창을 띄우면 **추가 정보 → 실행**을 누르세요. 서명되지 않은 프로그램이라 이 창이 떠요.

## 안드로이드 휴대폰에 설치하는 법
1. 휴대폰에서 Releases의 `scenemaker-android-*.apk`를 받아요.
2. 받은 파일을 눌러 설치해요. "출처를 알 수 없는 앱" 안내가 나오면 **설정 → 이 출처 허용**을 켜고 다시 설치하세요.
3. 예전 버전이 깔려 있으면 그 위에 그대로 설치하면 돼요(만든 프로젝트는 남아요).

## 업데이트 하는 법
새 버전이 나오면 씬메이커 오른쪽 아래에 알림이 떠요(v2026.12.1.8부터). 도움말(❓) 창의 🔄 업데이트 확인으로 직접 볼 수도 있어요.
1. `SceneMaker-Update.smpatch`와 `SceneMaker-Update-Apply.exe`를 받아요.
2. `SceneMaker-Update-Apply.exe`를 한 번 실행하세요. 같은 폴더의 패치를 바로 적용하고, 이후로는 `.smpatch` 파일을 **두 번 누르기만** 하면 업데이트돼요.
3. 씬메이커를 껐다가 다시 켜면 적용돼요. (제목 줄에 '업데이트 적용됨'이 보이면 성공)

예전 방식: `SceneMaker-Update.smpatch`와 `apply-update.cmd`를 같은 폴더에 받아 `apply-update.cmd`를 실행해도 돼요.

직접 넣으려면 `SceneMaker-Update.smpatch`를 `%LOCALAPPDATA%\SceneMaker\app.smpatch` 이름으로 복사하면 돼요.

> 패치는 씬메이커가 이미 설치된 PC에서만 동작해요. 설치 파일로 새로 설치했다면 그 버전의 패치는 따로 넣지 않아도 돼요.
