# 핸드오프 — 숨(Soom) 이어서 작업하기

> 마지막 기록: 2026-11-04 · 작업 브랜치 `ccr-16024f09-0oj18v`
> 다음 목표: **Mac(Xcode)에서 빌드 오류를 잡고, 앱을 계속 개선하기**

## 1. 지금 상태 한눈에

| 항목 | 상태 |
|---|---|
| 앱 | SwiftUI iPhone 호흡 앱. 기능은 README의 ‘기능’ 표대로 모두 코드로 작성됨 |
| 빌드 | ⚠️ **아직 확인 안 됨.** 지금까지는 Swift·Xcode가 없는 클라우드 환경에서 작업해서 컴파일과 테스트를 돌려 보지 못했다 |
| 테스트 | `Tests/SoomCoreTests`에 20개 (패턴 10 · 타임라인 7 · 통계 3). 실행 결과는 아직 없음 |
| 브랜치 | 최신 작업은 `ccr-16024f09-0oj18v`에 있다. `main`에 합치는 [PR #1](https://github.com/collabtk2026/soom-breathing/pull/1)이 열려 있다. 합치기 전까지 `main`에는 README 경로 수정, 진동 수정, 이 문서가 없다 |
| 최소 사양 | iOS 17, iPhone 전용, Xcode 16 이상 (Liquid Glass를 보려면 Xcode 26) |

### 커밋 기록

| 커밋 | 내용 |
|---|---|
| `176b852` | 앱 전체 추가 |
| `891bba8` | CGFloat 계산 타입 명시, 상세 시트가 닫힌 뒤 다음 화면 열기 |
| `cdf1188` | README 경로를 실제 구조에 맞게 수정, 일시정지 후 재개할 때 시작 진동이 울리지 않게 함 |
| (이 커밋) | 이 문서(HANDOFF.md)와 CLAUDE.md 추가 |

## 2. 컴퓨터에서 이어받기

```bash
git clone https://github.com/collabtk2026/soom-breathing.git
cd soom-breathing
git checkout ccr-16024f09-0oj18v
open Soom.xcodeproj
```

1. Xcode에서 `Soom` 타깃 → **Signing & Capabilities** → **Team**을 내 Apple 계정으로 고른다.
2. 번들 ID `com.soom.breathing`이 이미 쓰이고 있다는 오류가 나면 `com.내이름.soom`처럼 바꾼다.
3. 무료 개인 계정에서 HealthKit 서명 오류가 나면 같은 화면에서 **HealthKit** capability를 지운다. 앱은 그대로 동작하고, ‘건강 앱에 기록’만 쓸 수 없다.
4. 시뮬레이터 또는 iPhone을 고르고 ⌘B(빌드) → ⌘R(실행).

Claude Code로 이어가려면 이 폴더에서 `claude`를 실행하고 “HANDOFF.md 읽고 이어서 하자”라고 하면 된다. `CLAUDE.md`가 이 문서를 가리키고 있다.

## 3. 빌드 확인 순서 (다음에 할 일)

- [ ] **Core 테스트:** 터미널에서 `swift test`. Core만 따로 빌드하므로 가장 빨리 오류를 찾을 수 있다
- [ ] **앱 빌드:** Xcode에서 ⌘B. 오류는 Issue navigator(⌘5)에서 파일별로 확인한다
- [ ] **경고 확인:** 특히 동시성(Concurrency) 관련 경고 (아래 4번 참고)
- [ ] **시뮬레이터 실행:** 온보딩 → 홈 → 세션 → 완료 → 기록 탭 → 설정 탭 순서로 한 바퀴
- [ ] **실제 iPhone:** 진동(두 모드), 잠금 화면에서 소리 안내가 계속되는지, 전화가 오면 일시정지되는지
- [ ] 다 되면 PR #1을 `main`에 합치기. 합친 뒤에는 `git checkout main && git pull`로 `main`에서 작업한다

빌드 오류를 고칠 때는 오류 메시지 전체와 파일:줄을 Claude에게 그대로 붙여 넣으면 가장 빠르다.

## 4. 빌드 오류가 나면 먼저 볼 곳

코드를 읽고 미리 짚어 둔 곳이다. 실제로 오류가 났다는 뜻은 아니다.

| 위치 | 이유 / 대처 |
|---|---|
| `Soom/UI/Components/Components.swift` `glassCard` | iOS 26 `glassEffect`를 `#if compiler(>=6.2)`와 `#available(iOS 26.0, *)`로 감싸 두었다. Xcode 16에서 `Glass`나 `glassEffect`를 찾을 수 없다는 오류가 나면 이 조건을 먼저 확인한다 |
| `Soom/SoomApp.swift` `AppRouter.Tab` | iOS 18 SDK의 SwiftUI에도 `Tab` 타입이 있다. 지금은 항상 `AppRouter.Tab`으로 써서 괜찮을 것으로 보지만, 모호하다는 오류(ambiguous)가 나면 이름을 `AppTab` 등으로 바꾼다 |
| `Soom/Engine/AudioCueEngine.swift` | `NoiseGenerator.nextSample()`은 실시간 오디오 스레드에서 불린다. 그리고 `static var sessionUsers`는 메인 스레드에서만 쓴다고 가정한다. 빌드 설정을 Swift 6 언어 모드로 바꾸거나 기본 MainActor 격리를 켜면 오류가 날 수 있다. 지금 설정은 `SWIFT_VERSION = 5.0`이므로 이 설정은 바꾸지 말 것 |
| `Soom/Engine/BreathingSessionController.swift` | `@MainActor` 클래스다. Timer와 알림 콜백 안에서는 `MainActor.assumeIsolated`를 쓴다 |
| `Soom/UI/History/HistoryView.swift` | `import Charts`(iOS 16 이상)를 쓴다. 별도 설정은 필요 없다 |
| 복잡한 SwiftUI 수식 | “unable to type-check this expression in reasonable time” 오류가 나면 수식을 중간 `let` 변수로 나누고 `CGFloat`/`Double` 타입을 명시한다 (`891bba8`에서 같은 방식으로 고쳤다) |
| `Config/Info.plist` | `GENERATE_INFOPLIST_FILE = YES`와 같이 쓴다. 백그라운드 오디오 키만 들어 있다. 권한 문구는 빌드 설정의 `INFOPLIST_KEY_*`에 있다 |

## 5. 코드 작업 규칙 (지켜야 할 것)

- **`Soom/Core/`에는 `Foundation`만 import한다.** `Package.swift`가 이 폴더만 따로 빌드해 macOS·Linux에서 테스트한다. UIKit·SwiftUI를 넣으면 `swift test`가 깨진다.
- **새 파일은 `Soom/` 아래에 두면 Xcode 타깃에 자동으로 들어간다** (폴더 동기화 방식). `project.pbxproj`를 직접 고칠 필요가 없다.
- **시간은 `Date` 기준이다.** 진행 상태는 `SessionTimeline.snapshot(at:)` 순수 함수로만 계산한다. 프레임 수를 세는 방식으로 바꾸지 말 것.
- **`Preferences`에 설정을 추가할 때는** 속성 기본값, `CodingKeys`, `init(from:)` 세 곳에 모두 넣는다. 그래야 예전 저장 파일도 기본값으로 읽힌다 (`testPreferencesDecodeWithMissingKeys`가 확인함).
- **기본 호흡법의 단계 id는 고정 UUID다** (`Presets.pid(n)`). 새 프리셋을 추가할 때는 겹치지 않는 번호를 쓴다.
- 저장은 Application Support 폴더의 JSON 파일 세 개 `preferences.json`, `patterns.json`, `history.json`에 한다.
- UI 문구는 모두 한국어이고, 존댓말 ‘~세요/~어요’ 말투를 쓴다.

## 6. 남은 개선 거리 (백로그)

| 우선 | 내용 | 위치 |
|---|---|---|
| 높음 | 빌드와 테스트를 통과시키기 (3번 체크리스트) | — |
| 중간 | 들숨 도중에 재개하면 연속 진동이 그 시점 세기가 아니라 처음 세기부터 다시 올라간다. 재개 시점의 진행률로 시작 세기를 정하면 된다 | `HapticsEngine.phaseBegan`, `BreathingSessionController.resume()` |
| 중간 | ‘가장 많이 한 호흡’을 패턴 이름으로 집계해서, 내 패턴의 이름을 바꾸면 기록이 나뉜다. `patternID`로 묶고 최신 이름을 보여 주면 된다 | `Stats.favoritePatternName` |
| 낮음 | `NoiseGenerator`의 `targetGain`과 `kindRaw`를 잠금 없이 읽고 쓴다. 실사용에는 문제없지만 엄밀하게는 atomic으로 바꿀 수 있다 | `AudioCueEngine.swift` |
| 낮음 | UI 테스트나 스냅샷 테스트가 없다. 지금은 Core만 테스트한다 | `Tests/` |
| 아이디어 | 위젯·잠금 화면 Live Activity, Apple Watch 앱, 세션 중 심박 표시(HealthKit 읽기) | — |

## 7. 구조 요약

자세한 설명은 README의 ‘구조’를 본다.

```
Soom/SoomApp.swift   진입점, 탭 3개, AppRouter(화면 전환)
Soom/Core/           순수 로직: 단계·패턴·프리셋·타임라인·기록 통계·설정  ← swift test 대상
Soom/Engine/         세션 진행 컨트롤러, 소리 합성, 진동
Soom/Store/          JSON 저장소, HealthKit, 알림
Soom/UI/             Home · Session · History · Settings · Components
Tests/SoomCoreTests/ Core 테스트 20개
```
