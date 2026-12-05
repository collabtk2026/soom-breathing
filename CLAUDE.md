# CLAUDE.md

숨(Soom): SwiftUI로 만든 iPhone 호흡 앱. 작업을 시작하기 전에 **`HANDOFF.md`를 먼저 읽는다** (현재 상태, 다음 할 일, 빌드 오류 체크리스트, 백로그가 있다).

- 빌드: `open Soom.xcodeproj` → ⌘B. Core 테스트: `swift test` (`Package.swift`가 `Soom/Core`만 빌드함)
- `Soom/Core/`에는 `Foundation`만 import한다. UIKit·SwiftUI를 넣으면 `swift test`가 깨진다
- `Soom/` 아래 새 파일은 Xcode 타깃에 자동으로 포함된다 (폴더 동기화 방식)
- `SWIFT_VERSION = 5.0`을 유지한다 (오디오 스레드 코드 때문)
- UI 문구는 한국어 존댓말
- 작업을 마치면 `HANDOFF.md`의 상태, 커밋 기록, 백로그를 갱신한다
