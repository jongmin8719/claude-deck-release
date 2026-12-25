# Claude Deck 배포

Claude Deck 실행 파일 배포 전용 저장소입니다. 최신 버전은 [Releases](https://github.com/jongmin8719/claude-deck-release/releases/latest)에 있습니다.

## ⬇ [Claude Deck 최신 버전 받기](https://github.com/jongmin8719/claude-deck-release/releases/latest)

최신 릴리스 페이지 맨 위의 «(설치파일) 다운로드»를 누르면 바로 내려받습니다.

## ⬇ [하네스 키트 받기](https://github.com/jongmin8719/claude-deck-release/releases/download/kit-v1.2.0/claude-harness-kit-1.2.0.zip)

Claude Code를 더 안전하고 꼼꼼하게 쓰기 위한 설정 묶음입니다(Windows·macOS). Claude Deck과 별개라 따로 받아 설치하며, 자동 업데이트는 없습니다. 압축을 풀고 안의 `시작하기.md`를 따라 하세요.

## 📖 사용 설명서

처음 쓰는 사람을 위한 안내입니다. 누르면 HTML 파일을 받습니다. 받은 파일을 더블클릭하면 브라우저에서 열리고, 인터넷 없이도 읽을 수 있습니다.

- [Claude Deck 사용설명서 다운로드](https://github.com/jongmin8719/claude-deck-release/releases/download/guides/claude-deck-guide.html) — 설치, 매일 쓰는 법, 단축키, 문제 해결
- [하네스 키트 소개서 다운로드](https://github.com/jongmin8719/claude-deck-release/releases/download/guides/harness-kit-guide.html) — 설치하면 달라지는 것, 설치, wf 쓰는 법, 업데이트와 되돌리기

## Claude Deck 설치·실행

### Windows

릴리스 페이지의 «클로드 덱-<버전>(설치파일) 다운로드» 또는 «(휴대용) 다운로드»를 누르면 zip을 받습니다. 압축을 풀고 안의 exe를 실행합니다.

- **설치파일**: `ClaudeDeck-<버전>-setup.exe` — 설치하면 이후 업데이트를 앱이 알리고 재시작 때 설치합니다(권장).
- **휴대용**: `ClaudeDeck-<버전>-portable.exe` — 설치 없이 원하는 폴더에 두고 실행합니다.

처음 실행 때 «Windows의 PC 보호»(SmartScreen)가 뜨면 **추가 정보 → 실행**을 누릅니다(서명 없는 실행 파일이라 한 번 뜹니다).

### 맥 (Apple Silicon)

M1 이후 맥, macOS 13 이상에서 씁니다. 릴리스 페이지의 «(맥 — Apple Silicon) 다운로드»로 받습니다. Intel 맥에서는 열리지 않습니다.

1. 압축을 풀고 `ClaudeDeck.app`을 «응용 프로그램» 폴더로 옮깁니다.
2. 터미널에서 `xattr -dr com.apple.quarantine /Applications/ClaudeDeck.app`을 한 번 실행한 뒤 엽니다(개발자 서명이 없는 앱이라 필요합니다).
3. 새 버전은 앱이 알려 주기만 합니다. 릴리스 페이지에서 받아 같은 방법으로 바꿉니다.

나머지 파일(`.exe`·`latest*.yml`·`.blockmap`·Source code)은 자동 업데이트용이라 받지 않아도 됩니다.

소스는 이 저장소에 없습니다. 실행 중인 Deck이 새 버전을 확인할 때 이 저장소의 Releases를 읽습니다.
