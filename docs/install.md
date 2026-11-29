# 설치하기

USB 메모리로 한 번에 설치합니다(권장). 먼저 [시작 전에](start.md)의 준비물을 확인해 주세요.

## 1. 설치 파일 받기
**[JMK-Gen5W-USB.zip 받기](https://github.com/JMK-labs/jmk-gen5w/releases/latest/download/JMK-Gen5W-USB.zip)** (항상 최신판)

지난 버전은 [모든 버전](https://github.com/JMK-labs/jmk-gen5w/releases)에 있습니다.

## 2. USB 맨 위에 압축 풀기
USB 메모리 맨 위에 압축을 풉니다. 맨 위에 `NEMESIS.sh` 파일과 `packages` 폴더가 보여야 합니다.

## 3. 차에서 실행하기
시동을 켜고 USB를 꽂습니다. NEMESIS 창에서 `NEMESIS.sh`를 실행합니다.

## 4. 기다리기
아래 순서로 설치됩니다. 이미 있는 것은 업데이트됩니다.

1. JMK 런처 메뉴
2. Active Ambient
3. Wi-Fi Driver
4. Wireless AutoPlay + HUD · 계기판 길안내

다 끝나면 헤드유닛이 스스로 다시 시작합니다.

## 5. USB 빼고 동글 꽂기
USB 메모리를 빼고 Wi-Fi 동글을 꽂습니다. AX900급 동글은 꽂은 채로 헤드유닛을 켜야 잡힙니다. 켠 뒤에 꽂았으면 재부팅하세요.

## 6. 처음 설정
1. MAP 버튼을 1.5초 눌러 메뉴를 엽니다.
2. 왼쪽 줄 **Wi-Fi**를 누릅니다.
3. **주변 찾기**를 누릅니다.
4. 폰 핫스팟을 고르고 비밀번호를 넣습니다.

![Wi-Fi Driver 화면의 주변 네트워크 목록](img/install-1.png)

## 결과 확인
설치 결과는 USB 메모리의 `JMK-INSTALL-LOG.txt`에 남습니다. 건너뛴 프로그램이 있으면 그 이유도 적혀 있습니다.

## 건너뛴 프로그램이 있을 때
함께 쓸 수 없는 앱이 있으면 그 프로그램만 설치하지 않고 건너뜁니다.

| 이런 앱이 있으면 | 건너뛰는 것 |
|---|---|
| Leafia · 단풍 · HMG-API 등 다른 무선 프로젝션 | Wireless AutoPlay · HUD |
| 다른 USB Wi-Fi 패키지 | Wi-Fi Driver |
| 한국 모드 앱 | Wi-Fi Driver · Wireless AutoPlay (런처 메뉴와 앰비언트만 설치) |

1. 그 앱을 먼저 제거하고 재부팅합니다.
2. 다시 설치합니다.

메뉴의 **전체 설치하기**도 먼저 이것을 확인합니다. [업데이트](update.md#함께-쓸-수-없는-패키지가-있을-때)를 보세요.

## 제거하기
1. 왼쪽 줄 **설정** → **업데이트**로 갑니다.
2. 지울 프로그램 줄의 **제거**를 누르고, **한 번 더**를 누릅니다.

- Wireless AutoPlay와 HUD · 계기판 길안내는 한 쌍으로 제거됩니다.
- Wi-Fi Driver는 제거하면 바꾼 것을 원래대로 되돌립니다. 재부팅하면 끝납니다.
- 문제가 생기면 제거하고 재부팅하세요. 원래 상태로 돌아갑니다.

??? note "adb로 하나씩 설치하기 (adb를 쓰는 분만)"

    패키지 zip을 하나씩 설치할 때는 `nemesis install <zip>`을 씁니다.
