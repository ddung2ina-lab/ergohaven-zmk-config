# Ergohaven Trackball Mini v3.0

버튼 2개짜리 Trackball Mini v3.0용 ZMK 설정입니다. 키맵과 빌드 옵션은 [에르고하벤 공식 설정](https://github.com/ergohaven/ergohaven-zmk-config/tree/f99df5a5e146d168ecd01dc19d150a4d4244e5a5)과 일치합니다.

## 기본 동작

- 볼을 굴리면 커서가 움직입니다.
- 왼쪽 버튼은 좌클릭입니다.
- 오른쪽 버튼을 짧게 누르면 우클릭, 길게 누른 채 볼을 굴리면 정밀 모드로 작동합니다.
- 두 버튼을 동시에 짧게 누르면 휠 클릭, 두 버튼을 누른 채 볼을 굴리면 스크롤됩니다.

## 판매 전 기기 초기화

[에르고하벤 공식 릴리스](https://github.com/ergohaven/ergohaven-zmk/releases/tag/2026.03.16)에서 `settings_reset-ergohaven-zmk.uf2`와 `trackball_v3.0-ergohaven-zmk.uf2`를 받습니다.

1. 트랙볼을 USB로 연결하고 리셋 버튼을 빠르게 두 번 누릅니다.
2. 나타난 USB 드라이브에 `settings_reset-ergohaven-zmk.uf2`를 복사해 저장된 설정과 블루투스 페어링을 지웁니다.
3. 기기가 재시작하면 리셋 버튼을 다시 두 번 누르고 `trackball_v3.0-ergohaven-zmk.uf2`를 복사합니다.
4. 재시작 후 USB로 커서 이동과 좌우 클릭을 확인합니다.

이 저장소에서 직접 빌드한 파일은 [GitHub Actions](https://github.com/ddung2ina-lab/ergohaven-zmk-config/actions)의 성공한 실행에서 받을 수 있습니다.
