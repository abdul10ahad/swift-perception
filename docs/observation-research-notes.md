# SwiftUI Observation Research Notes

_Compiled 2026-07-11. First run of this research routine — no prior notes exist yet to diff against. See "Next check" at the bottom for where to look for delta on the next pass._

## 1. Mechanics — how observation actually works

### `@Observable` macro
- `@Observable` is a macro (not a property wrapper). It expands a plain class so every stored property gets `access`/`withMutation` tracking calls wired to a hidden `ObservationRegistrar`.
- Tracking is **property-level**, not object-level: SwiftUI's view body records exactly which properties were *read* during that render (via thread-local storage) and only invalidates the view when one of *those* properties changes. This is the core improvement over `ObservableObject`, where any `@Published` mutation fired `objectWillChange` and invalidated every observer regardless of which property it actually read.
- `ObservationRegistrar` (in `swiftlang/swift`) now uses a `Mutex`-backed critical section (`_ManagedCriticalState`) for all state mutation — `willSet`/`didSet` tracking and observer registration all happen inside that lock.
- `@ObservationIgnored` opts a stored property out of tracking (used heavily for injected dependencies, tasks, etc. — see BlinkNewArchitecture's own convention below).

### `withObservationTracking`
- Wraps a closure (`apply`), recording every tracked property read inside it; `onChange` fires once on the *first* subsequent mutation of any of those properties, then tracking stops (you re-arm it manually, which is what SwiftUI does every render).
- Semantics are "will-set": the callback can fire before the new value is actually stored.

### `@State` — changed materially in Xcode 27 / WWDC 2026
- `@State` converted from a `DynamicProperty`-conforming property wrapper into a **macro**. This enables **lazy initialization**: the initial-value expression (e.g. `@State private var model = FeatureModel()`) now runs exactly once, when SwiftUI first establishes storage for that view identity — not on every parent re-render.
- Previously, every time a parent view re-evaluated, a fresh `FeatureModel()` was constructed and immediately discarded (SwiftUI kept the original). For anything with non-trivial init work, that was wasted cost, and the standard workaround was to make the `@State` optional and populate it from `.task`.
- This change is **back-deployed** to iOS 17 / macOS 14 / tvOS 17 / watchOS 10 / visionOS 1 at the *runtime* level, but you need to build with **Xcode 27** to get the behavior.
- New caveat: don't assign to a `@State`-held observable from the view's `init()` — SwiftUI ignores that later assignment, so the model silently goes stale when dependencies change. Use `.task(id:)` for dependency-driven (re-)initialization instead.

### `@Environment`
- Supports `@Observable` types directly via `@Environment(Settings.self)` / `.environment(settings)`, with the same property-level tracking as `@State`.
- WWDC 2026 added a new environment value, `appearsActive`, for reacting to window/focus state (mostly iPad-relevant, not observation-mechanics per se, but shipped in the same wave of Observation-adjacent data-flow work).

### `Observations` async sequence (SE-0475, **implemented in Swift 6.2**)
- A general, non-SwiftUI way to get an `AsyncSequence` of values derived from `@Observable` state: `Observations { person.name }`.
- Solves **tearing**: naive `didSet`-based observation of two properties set back-to-back (`firstName`, then `lastName`) could emit an inconsistent intermediate value. `Observations` instead opens a transaction on the first `willSet` and only emits once the enclosing isolation reaches its next suspension point — i.e., once the whole synchronous batch of mutations for that isolation has settled.
- Also solves **sharing**: multiple concurrent iterators over the same `Observations` sequence all observe the same consistent values, without extra buffering, by resuming together off the same isolation.
- Requires the closure to be `@Sendable`/isolation-inheriting; available starting iOS 26 / Swift 6.2.
- Useful outside SwiftUI: background/data-processing code and tests can now observe `@Observable` models without depending on SwiftUI at all.

### SE-0506 "Advanced Observation Tracking" (**Accepted**, not yet shipped)
- Adds two lower-level primitives beyond `Observations`/`withObservationTracking`, explicitly aimed at *middleware/infrastructure* authors (e.g. bridging to UIKit/AppKit draw cycles, widget engines), not typical app code:
  - `withObservationTracking(options:_:onChange:)` — same shape as today, but with an `options: ObservationTracking.Options` set (`.willSet`, `.didSet`, `.deinit`) so you can request exactly the event types you need, including deinitialization of the observed object.
  - `withContinuousObservationTracking(options:apply:)` — re-arms itself automatically after each coalesced batch of changes (no manual re-subscription loop), returning a cancellable `ObservationTracking.Token`. The callback is isolated to whatever actor created the token (e.g. always `@MainActor` if set up there).
- New `ObservationTracking.Event` type exposes `.matches(_ keyPath:)` so you can tell *which* property changed without breaking access control, and `.cancel()` to stop further events mid-callback (e.g. cancel on `.willSet` to suppress the paired `.didSet`).
- This is the proposal to watch: it's the most direct signal of where fine-grained Observation control is headed next.

## 2. Current best practices (2026)

- **Model layer:** use `@Observable` reference-type "feature models" for anything with behavior; reserve `@State` for view-local, disposable state (toggles, form fields, transient UI flags).
- **`@Bindable`** for two-way bindings into an `@Observable` reference type from a view (`@Bindable var model: FeatureModel`), instead of `@State`/`@Binding` gymnastics.
- **`@ObservationIgnored`** on injected dependencies, one-off caches, or anything that shouldn't invalidate views when it changes.
- **Read only what you need in `body`** — because tracking is per-property, pulling a whole model into a local computed value that touches many properties defeats the fine-grained invalidation `@Observable` is built for.
- **Prefer `AsyncSequence`/`Observations` over Combine** for streaming state outside the view layer; Combine's `ObservableObject` model is now legacy for new code.
- **Post-Xcode 27:** stop using the "optional `@State` + `.task` to lazily construct" workaround — the macro's lazy init makes it redundant. Do not assign into a `@State` observable from `init()`; drive dependency-based (re)creation from `.task(id:)`.
- **Avoid manual `Task` lifecycle management tied to model `init`/`deinit`.** Expose an async `task()` action method on the model and drive it via the view's `.task { await model.task() }` — SwiftUI then owns start/cancellation, tied to the view's actual appearance, and the method is directly testable. (This is also VisioLab's own house rule in `architecture.md`; it composes naturally with `@Observable` + `@State`'s lifecycle guarantees.)
- **Team convention (BlinkNewArchitecture, Point-Free "Modern SwiftUI" style):**
  - Feature models are `@Observable @MainActor final class`, one per feature.
  - All state is `private(set)` except plain bindable form values; all mutation happens through internal action methods (`addButtonTapped`, `task`, etc.), never ad-hoc from the view.
  - Only `init` and callback closures (`onSaved`, `onDismissed`, using `unimplemented()` from swift-dependencies as the default) are `public`.
  - `LocalizedStringResource` is kept out of models entirely — models expose enums/booleans, and the *view* maps those to localized text. This keeps `@Observable` models UI-framework/localization-agnostic and easy to unit test.
  - Navigation uses `Destination` enums (often with `AlertState`) rather than a scattering of optional `@State` sheet flags.

## 3. Upcoming / recently landed changes to track

| Item | Status | Notes |
|---|---|---|
| SE-0475 `Observations` async sequence | **Implemented, Swift 6.2** | Transactional streaming of `@Observable` state; see §1. |
| SE-0506 Advanced Observation Tracking | **Accepted**, not yet implemented/shipped | `withObservationTracking(options:)`, `withContinuousObservationTracking`, `ObservationTracking.Event/.Options/.Token`. Aimed at middleware/UIKit-AppKit-bridge authors. |
| `@State` → macro, lazy `@Observable` init | **Shipped, Xcode 27 / WWDC 2026** | Back-deployed to iOS 17+/macOS 14+ runtime; requires building with Xcode 27. Removes the old optional-`@State`-plus-`.task` workaround; introduces the "don't assign in `init()`" caveat. |
| `WritableDocument` / `ReadableDocument` / `DocumentWriter` | **Shipped, WWDC 2026** | New document architecture integrates with Observation so document-backed views update only on the properties that actually changed; async snapshot+write keeps saves off the render path. |
| `@Environment(\.appearsActive)` | **Shipped, WWDC 2026** | Window/focus-state environment value; not observation-mechanics per se but shipped alongside this cycle's data-flow work. |
| AppKit/UIKit direct `@Observable` tracking | **Shipped, WWDC 2026** | `draw`, `updateConstraints`, `layout`, `updateLayer` (and Controller equivalents) now auto-track property reads, extending Observation's reach beyond SwiftUI. |

## 4. Point-Free's `swift-perception` — what it back-ports and why

**Purpose:** back-port `@Observable`, `withObservationTracking`, and `Observations` all the way to iOS 13 / macOS 10.15 / tvOS 13 / watchOS 6, for teams that can't yet raise their minimum deployment target to iOS 17 but still want the modern Observation-based architecture.

**How it works:**
- You mark classes `@Perceptible` instead of `@Observable`.
- `PerceptionRegistrar` is the key type: at runtime it checks the OS version and either delegates straight to the *native* `ObservationRegistrar` (iOS 17+, so behavior and performance match stock Observation exactly), or falls back to a custom hand-rolled tracking implementation on older OSes.
- Because pre-iOS 17 has no compiler-level hook into SwiftUI's view-body tracking, views must explicitly opt in by wrapping content in `WithPerceptionTracking { ... }`. Forgetting this doesn't silently break — it emits a runtime warning ("Perceptible state was accessed from a view but is not being tracked") so the gap is caught early instead of manifesting as "my view just doesn't update."
- `@Perception.Bindable` and the `@Environment`/`.environment()` integration are also back-ported with matching APIs, so migrating off Perception onto native Observation later is close to a find-and-replace (`@Perceptible` → `@Observable`, drop `WithPerceptionTracking`).
- `Perceptions` is the backport of `Observations` for the same pre-iOS-17 targets.

**Problem it solves that "just use `@Observable`" doesn't:** it lets libraries and apps in the Point-Free ecosystem (swift-dependencies, swift-navigation, swift-sharing, TCA, etc.) ship one Observation-based API surface that works identically whether the consuming app's deployment target is iOS 13 or iOS 18+, instead of forking their public API on `#available`.

**Relevance to our stack:** `swift-perception` v2.0.10 is already a *transitive* dependency of BlinkNewArchitecture (pulled in via the Point-Free package family — visible in `Tuist/Package.resolved`), even though the app's own feature models use native `@Observable` directly (the app's deployment target is iOS 17+). Nothing to change here — just useful to know it's in the dependency graph if a `WithPerceptionTracking`-related runtime warning or symbol ever shows up in a stack trace or crash log; it will belong to one of the swift-navigation/swift-dependencies/swift-sharing layers, not app code.

## Sources
- [Discover Observation in SwiftUI (WWDC23)](https://developer.apple.com/videos/play/wwdc2023/10149/)
- [Inside SwiftUI's Observation Framework — HackerNoon](https://hackernoon.com/inside-swiftuis-observation-framework)
- [swift/stdlib .../Observation/ObservationTracking.swift](https://github.com/swiftlang/swift/blob/main/stdlib/public/Observation/Sources/Observation/ObservationTracking.swift)
- [swift/stdlib .../Observation/ObservationRegistrar.swift](https://github.com/swiftlang/swift/blob/main/stdlib/public/Observation/Sources/Observation/ObservationRegistrar.swift)
- [SE-0395 Observability](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0395-observability.md)
- [SE-0475 Transactional Observation of Values (`Observations`)](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0475-observed.md)
- [SE-0506 Advanced Observation Tracking](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0506-advanced-observation-tracking.md)
- [Streaming changes with Observations — Swift with Majid](https://swiftwithmajid.com/2025/07/30/streaming-changes-with-observations/)
- [Michael Tsai — Swift 6.2: Observations](https://mjtsai.com/blog/2025/10/31/swift-6-2-observations/)
- [Initializing @Observable classes with the @State macro in Xcode 27 — nilcoalescing](https://nilcoalescing.com/blog/InitializingObservableClassesWithTheStateMacroInXcode27/)
- [SwiftUI's @State is now a macro — Livsy Code](https://livsycode.com/swiftui/swiftuis-state-is-now-a-macro/)
- [WWDC 2026 — What's New in SwiftUI: A Developer's Breakdown — DEV Community](https://dev.to/arshtechpro/wwdc26-whats-new-in-swiftui-a-developers-breakdown-1333)
- [SwiftUI Adds New Document Protocol, Improves Performance, and More — InfoQ](https://www.infoq.com/news/2026/07/swiftui-wwdc26/)
- [pointfreeco/swift-perception — README](https://github.com/pointfreeco/swift-perception/blob/main/README.md)
- [Perception: A back-port of @Observable — Point-Free blog](https://www.pointfree.co/blog/posts/129-perception-a-back-port-of-observable)
- [Using @Observable on Older iOS Versions with Perception — Andy Kolean](https://medium.com/@andykolean_89531/using-observable-on-older-ios-versions-with-perception-9c39524da272)
- VisioLab `BlinkNewArchitecture` — `architecture.md`, `styleguide.md` (internal conventions referenced in §2)

## Next check
This is the first run of this research routine, so there's no prior version to diff against. On the next pass:
- Re-check the [swift-evolution proposals directory](https://github.com/swiftlang/swift-evolution/tree/main/proposals) for movement on SE-0506 (still "Accepted" as of this writing — watch for "Implemented").
- Check `swift.org/blog` "What's new in Swift" monthly posts for any new Observation-related proposal pitches.
- Check the Point-Free blog and `pointfreeco/swift-perception` releases for a version bump past 2.0.10 or a "Perception 3.0" style post.
- Check Apple's WWDC session list for any dedicated Observation/data-flow session (none was found by title for WWDC 2026; the changes above were scattered across the general "What's New in SwiftUI" and "What's New in SwiftData" sessions).
