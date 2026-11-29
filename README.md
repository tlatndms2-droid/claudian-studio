# Claudian Studio

[Claudian](https://github.com/YishenTu/claudian)(Yishen Tu 작)을 고친 개인판입니다. 원작 기능은 그대로 두고, 작업 공간 기능을 더해 갑니다.

> 원작 Claudian과는 관련 없는 비공식 개인판입니다. 원작에서 생긴 문제는 원작 저장소에, 이 개인판에서 생긴 문제는 이 저장소에 알려 주세요.

## 원작과 다른 점 (2.3.47-studio.5)

원작 버전: Claudian 2.3.47 (`upstream/main.js`)

1. **떠 있는 채팅창(젠 모드) 표시 조건**: 사이드바가 접혀 있거나 해당 Claudian 탭이 선택되지 않았으면 떠 있는 채팅창을 보여 줍니다.
2. **떠 있는 채팅창 전용 탭**: 시작할 때 사이드바 Claudian 탭 묶음에 두 번째 Claudian 탭을 자동으로 만들고, 이 탭을 떠 있는 채팅창으로 씁니다. 사이드바 Claudian과는 대화가 따로 갑니다. 이 탭은 ID로 따로 기억되고 사이드바에서 숨겨집니다. 이 탭이 없어지면 다시 만들지만, 일반 사이드바 Claudian 탭은 닫으면 닫힌 채로 둡니다.
3. **명령 추가**: `떠 있는 채팅창 보이기/숨기기`. 보이기/숨기기 상태는 볼트마다 저장됩니다. (단축키는 직접 지정, 예: Alt+C)

## 설치

### BRAT
1. [BRAT](https://github.com/TfTHacker/obsidian42-brat) 플러그인을 설치합니다.
2. `Add beta plugin`에 `tlatndms2-droid/claudian-studio`를 입력합니다.

### 직접 설치
1. [Releases](https://github.com/tlatndms2-droid/claudian-studio/releases)에서 `main.js`, `manifest.json`, `styles.css`를 받습니다.
2. 볼트의 `.obsidian/plugins/claudian-studio/` 폴더에 넣습니다.
3. 옵시디언 설정 → 커뮤니티 플러그인에서 `Claudian Studio`를 켭니다.

원작 Claudian과 함께 켜 두면 화면 종류(view)가 겹칠 수 있으니, 둘 중 하나만 켜는 것을 권장합니다.

## 원작 업데이트 반영

원작에 새 버전이 나오면 새 `main.js`에 위 수정 사항을 다시 적용합니다. `upstream/main.js`와 루트의 `main.js`를 비교하면 고친 부분을 찾을 수 있습니다.

## 라이선스

MIT. 원작 저작권(Copyright (c) 2025 Yishen Tu)은 [LICENSE](LICENSE)에 그대로 남겨 두었습니다.
