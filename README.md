# 씬메이커 (SceneMaker) 내려받기

씬메이커 설치 파일과 업데이트 파일을 내려받는 곳이에요. 소스 코드는 여기에 없어요.

## 내려받기
오른쪽 **Releases**에서 최신 버전을 누르고 필요한 파일을 받으세요.

| 파일 | 설명 |
|---|---|
| `SceneMaker-Setup.exe` | 설치 파일 (처음 설치할 때, 약 330MB) |
| `SceneMaker-Update.smpatch` | 업데이트 패치 (이미 씬메이커를 설치한 PC용) |
| `apply-update.cmd` | 패치를 자동으로 넣어 주는 파일 |

## 처음 설치하는 법 (Windows 10·11)
`SceneMaker-Setup.exe`를 받아 실행하세요.
Windows가 "PC 보호" 창을 띄우면 **추가 정보 → 실행**을 누르세요. 서명되지 않은 프로그램이라 이 창이 떠요.

## 업데이트 하는 법
1. `SceneMaker-Update.smpatch`와 `apply-update.cmd`를 **같은 폴더**에 받아요.
2. 씬메이커를 끄고 `apply-update.cmd`를 두 번 눌러 실행해요.
3. 씬메이커를 다시 켜면 적용돼요.

직접 넣으려면 `SceneMaker-Update.smpatch`를 `%LOCALAPPDATA%\SceneMaker\app.smpatch` 이름으로 복사하면 돼요.

> 패치는 씬메이커가 이미 설치된 PC에서만 동작해요. 설치 파일로 새로 설치했다면 그 버전의 패치는 따로 넣지 않아도 돼요.
