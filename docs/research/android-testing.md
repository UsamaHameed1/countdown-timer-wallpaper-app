# Testing a native Android app: tools and practices

Research for issue #17. Researched 2026-12-19 against: Compose UI 1.13.1 (stable, 2026-12-02), Glance 1.2.0 (stable, 2026-08-26), Robolectric 4.18.1 (latest; 4.19-beta-1 in pre-release), Roborazzi 1.82.0, Paparazzi 2.0.0-alpha06 (last non-alpha 1.3.5), Compose Preview Screenshot Testing engine 0.0.1-alpha16 (on AGP 9.5 test suites), UI Automator 2.4.1 (2026-11-04), androidx.test 1.7.0 / Espresso 3.7.0, WorkManager 2.12.0, Room 2.8.5, kotlinx.coroutines 1.11.0 (1.12.0-rc01 in pre-release), Turbine 1.2.1, MockK 1.14.13, android-junit5 plugin 2.0.2, kotlinx-datetime 0.9.0.

Every claim carries one of these labels:

- **[documented]**: official Android/AndroidX/Kotlin/Google docs.
- **[tool docs]**: the tool's own documentation or README/releases (Robolectric, Roborazzi, Paparazzi, Turbine, MockK, Maestro, Firebase, GitHub).
- **[source]**: read from source code, not stated in docs.
- **[community]**: blog posts, talks, Stack Overflow, common practice only.
- **[inference]**: my own reasoning, untested.

## Answer

**Put almost all testing effort into fast local JVM tests of plain Kotlin logic: the time-remaining and calendar-month arithmetic, the scheduling decisions for Alerts and Pings, and the state rules for Countdowns. Make that logic testable by injecting a `java.time.Clock` (or `kotlin.time.Clock`) and a `ZoneId` everywhere, and use fakes, not mocks. On top of that, add a thin layer of Robolectric-backed local tests for Compose screens (Compose UI test v2 APIs), Glance widget content (`runGlanceAppWidgetUnitTest`), alarm and notification wiring (`ShadowAlarmManager`, `ShadowNotificationManager`), and Roborazzi screenshot tests of the Compose UI and of the wallpaper's extracted Canvas renderer. Run all of that on every push on a free `ubuntu-latest` runner. Keep instrumented tests few: Room on a Gradle Managed Device or emulator, and a handful of UI Automator smoke tests. The things that make this app hard (OEM background kills on MIUI, exact alarm delivery under Doze on real phones, the launcher actually ticking the `Chronometer`, the wallpaper actually showing on the lock screen) have no good automated story. Cover them with a written manual test plan run on the Xiaomi (Android 9, MIUI) and Samsung (Android 13, One UI) phones before each release.**

Key points:

- Google's own strategy page says "Most apps should have many small tests and relatively few big tests", and lists Robolectric as a normal place for component and feature UI tests. **[documented]** https://developer.android.com/training/testing/fundamentals/strategies
- Google prefers fakes over mocks; its "Now in Android" sample uses no mocking library at all. **[documented]** https://developer.android.com/training/testing/fundamentals/test-doubles, https://github.com/android/nowinandroid
- Time is the core risk of this app. Inject a clock. Do not rely on Robolectric's clock shadows or coroutine virtual time to fake "now". **[inference]**
- Use Robolectric 4.18+ (min SDK 24, which is fine for minSdk 28). **[tool docs]** https://github.com/robolectric/robolectric/releases/tag/robolectric-4.18
- For screenshots, prefer Roborazzi (Robolectric Native Graphics) over the official Compose Preview Screenshot Testing tool and Paparazzi. The official tool is still alpha/experimental and needs AGP 9.5 test suites; Paparazzi 2.x is alpha; and neither of them can render the wallpaper's Canvas output inside a real-ish Android runtime. **[inference]** from the sources in section 5.
- CI is free for a public repo on standard runners; a private repo on GitHub Free gets $12 of compute a month. **[tool docs]** https://docs.github.com/en/billing/concepts/product-billing/github-actions

## Android testing in web / Flutter / Expo terms

| Android tool | Nearest web / Flutter / Expo equivalent | What's different |
|---|---|---|
| Local JVM test (`src/test`, JUnit 4) | Jest / Vitest unit test; Flutter `test()` | Runs on your PC's JVM. Android classes are stubs that throw unless you add Robolectric. |
| Robolectric | jsdom for Android | Simulates a large part of the Android framework in the JVM. Lower fidelity than a device; no real screen, some APIs partial. |
| Instrumented test (`src/androidTest`) | Playwright / Detox run against a real browser or device; Flutter `integration_test` | Runs on an emulator or phone. Slow, needs a device in CI. |
| Compose UI test (`createComposeRule`, `onNodeWithText`) | Testing Library (`getByText`, `fireEvent`); Flutter widget test (`WidgetTester`, `find.text`) | Finds nodes through the semantics tree (like the accessibility tree). Runs on Robolectric or on a device. |
| `mainClock` in Compose tests | Jest fake timers; Flutter `tester.pump(duration)` | Advances Compose's frame clock only, not wall-clock time. |
| `runTest` + `TestDispatcher` | Jest fake timers for promises; Flutter `fakeAsync` | Virtual time for coroutines `delay()`. Does not change `System.currentTimeMillis()` (see section 3). |
| Turbine | `jest` async iterator helpers; Flutter `expectLater(stream, emitsInOrder(...))` | Asserts on Kotlin `Flow` emissions one at a time. |
| Screenshot test (Roborazzi, Paparazzi, Compose Preview Screenshot Testing) | Flutter golden test; Jest image snapshot; Playwright `toHaveScreenshot` | Renders on the JVM (Robolectric or Layoutlib), not on a phone. Output differs slightly between OSes and CPU architectures. |
| Glance unit test (`runGlanceAppWidgetUnitTest`) | Testing Library on a component tree, but with no DOM rendering | Checks the widget's composable tree (text, tags, click actions). Does not render pixels or RemoteViews. |
| UI Automator | Playwright driving the whole OS; Detox/Appium | Drives any app, the launcher, the notification shade and system dialogs. Device only. |
| Espresso | Testing Library for the old XML View system | Mostly irrelevant for a Compose-only app. |
| Maestro | Detox / Maestro (same tool, also used with React Native) | YAML flows from outside the app. Third-party. |
| Gradle Managed Devices | `playwright install` + a managed browser | Gradle creates, boots and tears down emulators for you. |
| `adb` shell commands (`dumpsys alarm`, `dumpsys deviceidle force-idle`) | Chrome DevTools protocol tricks | The only way to force Doze or inspect scheduled alarms on a device. |

## 1. Strategy: what to cover with local, instrumented and screenshot tests

### Official recommendation

- Tests form a pyramid: "Most apps should have many small tests and relatively few big tests." **[documented]** https://developer.android.com/training/testing/fundamentals/strategies
- Google's 5-layer model (unit, component, feature, application, release candidate) places unit tests on the host, component and feature tests on Robolectric or emulators, and application and release-candidate tests on emulators and devices. **[documented]** same URL.
- Suggested cadence: unit and component tests on every commit; feature tests pre-merge; application tests post-merge; release-candidate tests pre-release on many devices. **[documented]** same URL.
- "Consider the lowest layer of the pyramid that can give the team the right level of feedback." **[documented]** same URL.
- The same page explicitly lists manual testing as part of a strategy, for release candidates and exploratory testing. **[documented]** same URL.
- Screenshot testing "is the recommended way to verify visual attributes in Compose UIs", but keep screenshot tests "to a minimum" and avoid combining every theme × font size × screen. **[documented]** https://developer.android.com/training/testing/ui-tests/screenshot
- Robolectric: use it for "isolated UI behavior tests" and for screenshots "when the pixel accuracy is not critical"; for plain unit tests, use it only "as a last resort". **[documented]** https://developer.android.com/training/testing/local-tests/robolectric

### Right-sized proportion for this app **[inference]**

| Layer | Where it runs | Rough share | What goes here |
|---|---|---|---|
| Pure Kotlin unit tests | JVM, no Robolectric | ~60–70% | Time-remaining formatting, calendar-month arithmetic, DST and zone cases, Countdown state rules (**Time's up**, **Completed Countdown**, **Reactivate**), Alert and Ping schedule calculation, Pinned Countdown ordering. |
| Robolectric component tests | JVM + Robolectric | ~20–30% | Compose screens, Glance widget content, alarm scheduler wiring, notification building, boot/permission-change receivers. |
| Screenshot tests | JVM + Robolectric Native Graphics | a few dozen images | Key Compose screens in light/dark and one large font; widget layouts; the wallpaper renderer for 1, 2 and 3 Pinned Countdowns. |
| Instrumented tests | Emulator (GMD) or phone | a handful | Room DAO and migrations, one UI Automator smoke flow. |
| Manual test plan | Xiaomi + Samsung phones | per release | Alarm delivery under Doze and OEM battery savers, wallpaper on lock screen, widget ticking on the real launcher. |

## 2. Unit tests: JUnit, coroutines, Flow, test doubles

### JUnit 4 vs 5/6

- Android docs still write local tests "as a JUnit 4 test class" and list `junit:junit` as the required dependency. **[documented]** https://developer.android.com/training/testing/local-tests
- JUnit 6 is "the current generation" upstream and "requires Java 17 and Kotlin 2.1 or above". **[tool docs]** https://junit.org/
- AndroidX test rules (Compose `createComposeRule`, `GrantPermissionRule`) are JUnit 4 `TestRule`s. **[documented]** https://developer.android.com/develop/ui/compose/testing, https://developer.android.com/reference/androidx/test/rule/GrantPermissionRule
- JUnit 5+ on Android needs the third-party `de.mannodermaus.android-junit` plugin (2.0.2; AGP 8.2+). Instrumented JUnit 5 needs API 26+ devices; JUnit 6 instrumented needs API 35+ devices, so it cannot run on either test phone. **[tool docs]** https://github.com/mannodermaus/android-junit5
- Robolectric added experimental JUnit Jupiter support in 4.19-beta-1 ("The API may change before it is stable"). **[tool docs]** https://github.com/robolectric/robolectric/releases/tag/robolectric-4.19-beta-1
- **Right-sized:** stay on JUnit 4 everywhere. One runner, every AndroidX rule works, no extra plugin. **[inference]**

### Coroutines and Flow

- Add `kotlinx-coroutines-test`; wrap coroutine tests in `runTest`, which skips `delay()` using virtual time. **[documented]** https://developer.android.com/kotlin/coroutines/test
- `StandardTestDispatcher` (default) queues new coroutines until you `advanceUntilIdle()`, `advanceTimeBy()` or `runCurrent()`; `UnconfinedTestDispatcher` starts them eagerly. "There should only be one scheduler instance used in a test." **[documented]** same URL.
- Inject dispatchers (or a `CoroutineScope`) instead of hard-coding `Dispatchers.IO`; replace `Main` with `Dispatchers.setMain` in a `MainDispatcherRule`. **[documented]** same URL.
- For flows: prefer asserting `StateFlow.value`; `stateIn(WhileSubscribed)` needs a collector in `backgroundScope`. Google's page shows Turbine as a "convenient" third-party option. **[documented]** https://developer.android.com/kotlin/flow/test
- Turbine 1.2.1: `flow.test { awaitItem() }`. Its timeout is "a wall clock time timeout that ignores `runTest`'s virtual clock time" (default 3 s). **[tool docs]** https://github.com/cashapp/turbine
- kotlinx.coroutines 1.11.0 is the latest stable; 1.12.0-rc01 fixes `runTest` not waiting for `backgroundScope` tasks. **[tool docs]** https://github.com/Kotlin/kotlinx.coroutines/releases

### Fakes vs mocking libraries

- Google: fakes are "**preferred**"; stubs and spies are discouraged; "Complex mocks should be avoided." **[documented]** https://developer.android.com/training/testing/fundamentals/test-doubles, https://developer.android.com/training/testing/local-tests
- Now in Android "notably does not use any mocking libraries"; repositories are interfaces with test implementations that expose test hooks. **[documented]** https://github.com/android/nowinandroid
- Mockito, mockito-kotlin and MockK are still listed as optional dependencies on the local-tests page. **[documented]** https://developer.android.com/training/testing/local-tests
- MockK is active: 1.14.13 released 1 Dec (year not shown on the page; footer © 2026). **[tool docs]** https://github.com/mockk/mockk/releases
- **Right-sized:** no mocking library. Write `FakeCountdownRepository`, `FakeAlarmScheduler`, `FakeNotifier` behind small interfaces. Add MockK later only if a real need shows up. **[inference]**

## 3. Time logic and the clock (hard part)

The app shows time remaining to the second, with calendar months, across time zones and DST. This logic deserves the densest tests.

### How to control "now"

| Option | Status | Use it for |
|---|---|---|
| `java.time.Clock` injected | JDK API. Javadoc: "Best practice for applications is to pass a `Clock` into any method that requires the current instant and time-zone"; `Clock.fixed` and `Clock.offset` exist mainly for testing. **[documented]** https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/time/Clock.html | All domain logic. Works on minSdk 28 without desugaring (java.time is API 26+). **[inference]** |
| `kotlin.time.Clock` / `kotlin.time.Instant` | In the stdlib since Kotlin 2.3; page shows no experimental marker. Docs advise passing a `Clock` instead of calling `Clock.System`. **[documented]** https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.time/-clock/ | Alternative to `java.time.Clock` if the domain layer uses kotlin.time types. |
| kotlinx-datetime | 0.9.0, "experimental". Its own `Clock`/`Instant` were removed in 0.7.0 in favour of the stdlib ones. **[tool docs]** https://github.com/Kotlin/kotlinx-datetime | Only if you want its `LocalDateTime`/`TimeZone` API; java.time already covers this on API 28. **[inference]** |
| `kotlin.time.TestTimeSource` | Since Kotlin 1.9; advance with `+=`. **[documented]** https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.time/-test-time-source/ | Elapsed-time logic (monotonic), not wall-clock dates. |
| `runTest` virtual time (`testScheduler.currentTime`, `advanceTimeBy`) | "The current virtual time in milliseconds" of the scheduler. **[documented]** https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-test/kotlinx.coroutines.test/-test-coroutine-scheduler/ | Testing a once-per-second ticker loop (`while { emit; delay(1000) }`). It does not move any wall clock. **[inference]** |
| Robolectric `ShadowSystemClock.advanceBy(Duration)` | Implements `SystemClock` and `System.currentTimeMillis()` "through ShadowWrangler"; behaviour depends on looper mode. **[tool docs]** https://robolectric.org/javadoc/latest/org/robolectric/shadows/ShadowSystemClock.html | Framework code that reads `SystemClock` (Handler delays, alarms in Robolectric). |
| Robolectric `robolectric.useRealWallClock=true` | New opt-in in 4.19-beta-1; "will be the default in a future release". **[tool docs]** https://github.com/robolectric/robolectric/releases/tag/robolectric-4.19-beta-1 | Warning sign: Robolectric's clock behaviour is changing. Do not build tests on it. **[inference]** |
| WorkManager `Configuration.setClock` | Added in 2.9.0 to drive Worker test sequencing. **[documented]** https://developer.android.com/jetpack/androidx/releases/work | Only if WorkManager is adopted. |

**Recommendation [inference]:**

- One `TimeProvider`-style seam (or simply `Clock` + `ZoneId`) passed into the domain layer, the ViewModels, the wallpaper renderer, the widget content builder and the alarm scheduler.
- In tests, use a small mutable `FakeClock(var instant)` that tests can step forward, so "tick" tests and "deadline passes → Time's up" tests read naturally.
- Keep the 1-second ticker as a tiny `Flow` that reads the injected clock each tick; test it with `runTest` + `advanceTimeBy(1000)` + the fake clock moved in step.

### What to test (date/time cases) **[inference]**

- Calendar months: deadlines on the 29th/30th/31st, Feb 28/29, leap years, month-end to month-end.
- DST: a deadline across spring-forward and fall-back in a zone with DST (for example `Europe/London`, `America/New_York`), plus a zone with a 30-minute DST shift (`Australia/Lord_Howe`) and a zone with no DST (`Asia/Karachi`).
- Zone change while a Countdown is running (user travels): the deadline is an instant, the display is local.
- Exactly at the deadline, one second before, one second after: the switch to **Time's up** and the start of **Time elapsed**.
- Long ranges: years ahead, years of Time elapsed.
- Parameterized tests (JUnit 4 `Parameterized` or a simple table loop) keep these cheap.

### A tzdata caveat **[inference]**

- Local JVM tests use the host JDK's time-zone database; phones use Android's own copy, which updates separately. Tests that depend on a recent zone-rule change can pass on CI and differ on the Xiaomi (Android 9). Prefer zones with long-stable rules in tests.

## 4. Compose UI tests

- Add `androidx.compose.ui:ui-test-junit4` (+ `ui-test-manifest` for `createComposeRule()`); find nodes by text, content description or `testTag` through semantics. **[documented]** https://developer.android.com/develop/ui/compose/testing
- **v2 testing APIs:** `createComposeRule`, `createAndroidComposeRule`, `runComposeUiTest` now live in `...junit4.v2` / `...test.v2`; v1 is deprecated. v2 uses `StandardTestDispatcher` for composition instead of `UnconfinedTestDispatcher`. Available from 1.11.0-alpha03; `ComposeUiTestConfig` from 1.13. **[documented]** https://developer.android.com/develop/ui/compose/testing/migrate-v2
- With v2, use `runComposeUiTest { }` when the test also needs coroutine virtual time: it shares one clock between Compose and `runTest`. Mixing `createComposeRule` with a separate `runTest` "creates two separate clocks". **[documented]** same URL.
- Compose 1.13 defaults tests to `InputMode.Touch`. **[documented]** https://developer.android.com/jetpack/androidx/releases/compose-ui
- `mainClock.autoAdvance = false` + `advanceTimeBy(ms)` / `advanceTimeByFrame()` controls animations and recomposition timing. `MainTestClock` "doesn't control Android's measure and draw passes". **[documented]** https://developer.android.com/develop/ui/compose/testing/synchronization
- `mainClock` is the Compose frame clock, not the app's notion of "now". A countdown screen should read the injected app clock; the test moves the fake clock and then lets Compose settle with `waitForIdle()`. **[inference]**
- Compose tests in `src/test` run on Robolectric; Google says Robolectric fidelity is "more than enough" for behaviour tests such as "the UI has changed after clicking a button". Device tests are still needed for system UI such as edge-to-edge. **[documented]** https://developer.android.com/training/testing/local-tests/robolectric
- Current versions: Compose UI 1.13.1 stable, 1.14.0-alpha03. **[documented]** https://developer.android.com/jetpack/androidx/releases/compose-ui
- **Right-sized:** write Compose UI tests in `src/test` with Robolectric; promote one or two to `androidTest` only if a bug appears that Robolectric misses. **[inference]**

## 5. Screenshot tests

| Tool | Version / status | Renderer | Fits this app? |
|---|---|---|---|
| Compose Preview Screenshot Testing (Google) | Standalone plugin `com.android.compose.screenshot` 0.0.1-alpha16 is "no longer maintained"; the replacement uses AGP test suites, needs AGP 9.5.0-alpha03+ and is "Experimental… APIs and DSL syntax are subject to change". **[documented]** https://developer.android.com/studio/preview/compose-screenshot-testing, https://developer.android.com/studio/preview/compose-screenshot-testing-with-testsuites | Layoutlib (Android Studio's preview renderer), host-side. **[documented]** https://developer.android.com/training/testing/ui-tests/screenshot | Only `@PreviewTest` Compose previews. Cannot render a Canvas from a `WallpaperService` or Glance RemoteViews (no evidence it can). **[inference]** |
| Roborazzi | 1.82.0 (13 Dec). Needs Robolectric 4.10+, `@GraphicsMode(NATIVE)`; you pick the Robolectric version. Can generate tests from Compose previews (ComposablePreviewScanner 0.10.0+). **[tool docs]** https://github.com/takahirom/roborazzi, https://github.com/takahirom/roborazzi/releases | Robolectric Native Graphics (RNG). | Yes. Works alongside normal Robolectric tests; README lists captures of Compose nodes, Views and Bitmaps, so a wallpaper frame drawn into a `Bitmap` can be compared. Used by Now in Android. **[tool docs]** / **[documented]** https://github.com/android/nowinandroid |
| Paparazzi | 2.0.0-alpha06 (18 Dec; LayoutLib 17, AGP 9.4.1, API 37); 2.0.0-alpha04+ requires Java 21; last non-alpha 1.3.5. **[tool docs]** https://github.com/cashapp/paparazzi/releases | LayoutLib, no device or emulator. **[tool docs]** same URL | Good for static Compose/View snapshots; does not run inside Robolectric, so it cannot share setup with Robolectric tests. **[documented]** Google's split of "Layoutlib-based" vs "RNG" tools, https://developer.android.com/training/testing/ui-tests/screenshot |

Notes:

- RNG "doesn't work properly on older SDK versions"; Roborazzi recommends API 28+ for screenshots. **[tool docs]** https://github.com/takahirom/roborazzi
- Screenshots differ across OSes and even between Linux arm64 and x86_64; record and verify on the same platform. Google suggests recording on CI. **[tool docs]** same URL; **[documented]** https://developer.android.com/training/testing/ui-tests/screenshot
- Now in Android records baselines on Linux CI. **[documented]** https://github.com/android/nowinandroid
- The developer works on Windows. Local runs on Windows will likely not match Linux CI images; treat CI as the only place that records and verifies, or set a small tolerance (`changeThreshold`). **[inference]** from the above.
- **Right-sized:** Roborazzi, a few dozen images, recorded on CI, committed to git (no LFS until the count grows). **[inference]**

## 6. Storage and background work: Room, DataStore, WorkManager

### Room (2.8.5)

- Google recommends DB tests "on a device that runs Android", with an in-memory database. **[documented]** https://developer.android.com/training/data-storage/room/testing-db
- "We don't recommend Android local unit tests with Robolectric. Use local JVM tests using Room KMP instead", with `BundledSQLiteDriver` so host and device use the same SQLite. **[documented]** same URL.
- Migrations: export schemas (`room { schemaDirectory(...) }`) and test with `MigrationTestHelper`. **[documented]** https://developer.android.com/jetpack/androidx/releases/room
- **Right-sized:** hide Room behind a repository interface; test business logic against a fake. Write a small set of DAO and migration tests as instrumented tests run on a Gradle Managed Device. Revisit host-side Room tests only if the data layer becomes a separate KMP/JVM module. **[inference]**

### DataStore

- No official DataStore testing guide surfaced. Common practice: create the DataStore on a temp file per test with a test scope, delete it after. **[community]** https://medium.com/androiddevelopers/datastore-and-testing-edf7ae8df3d8
- Now in Android's instrumentation tests use the real DataStore with a temporary folder wiped after each test. **[documented]** https://github.com/android/nowinandroid
- **Right-sized:** wrap DataStore in a small settings repository; fake it in unit tests; one temp-file test of the real implementation. **[inference]**

### WorkManager (2.12.0), only if adopted

- `work-testing` gives `WorkManagerTestInitHelper`, `SynchronousExecutor` and `TestDriver` (`setInitialDelayMet`, `setAllConstraintsMet`, `setPeriodDelayMet`). **[documented]** https://developer.android.com/develop/background-work/background-tasks/testing/persistent/integration-testing
- For `CoroutineWorker`, Google "highly" recommends `TestListenableWorkerBuilder`. **[documented]** same URL.
- WorkManager does not run during Doze, so it is not a delivery path for Alerts. **[documented]** https://developer.android.com/training/monitoring-device-state/doze-standby

## 7. Alerts and Pings: alarms, notifications, permissions (hard part)

An **Alert** is a one-off notification at a lead time or at the deadline; a **Ping** is a recurring "time left" notification. Both are scheduled with exact alarms.

### Split the code so most of it is pure Kotlin **[inference]**

1. `AlertPlanner` / `PingPlanner`: given Countdowns, settings, `now` and `ZoneId`, return the list of next trigger instants. Pure unit tests.
2. `AlarmScheduler` interface with an `AndroidAlarmScheduler` that calls `AlarmManager`. Robolectric test.
3. `AlarmReceiver` → builds and posts the notification, then schedules the next Ping. Robolectric test.
4. Boot and permission-change receivers that re-plan everything. Robolectric test.

### Local (Robolectric) checks

- `ShadowAlarmManager.getScheduledAlarms()` lists alarms "ordered from earliest to latest"; `peekNextScheduledAlarm()`; `fireAlarm(alarm)` fires one (useful for "delayed or reordered" alarms); static `setCanScheduleExactAlarms(boolean)` sets what `canScheduleExactAlarms()` returns. **[tool docs]** https://robolectric.org/javadoc/latest/org/robolectric/shadows/ShadowAlarmManager.html
- `ShadowNotificationManager`: `getAllNotifications()`, `getNotification(id)`, `getActiveNotifications()`, `setNotificationsEnabled()`, `getNotificationChannels()`. **[tool docs]** https://robolectric.org/javadoc/latest/org/robolectric/shadows/ShadowNotificationManager.html
- These prove the app *asked* for the right alarm and *built* the right notification. They prove nothing about delivery on a real phone. **[inference]**

### Permissions

- `SCHEDULE_EXACT_ALARM` is denied by default for new installs targeting Android 13+ on Android 14+; check `canScheduleExactAlarms()`, listen for `ACTION_SCHEDULE_EXACT_ALARM_PERMISSION_STATE_CHANGED`, and "gracefully degrade". **[documented]** https://developer.android.com/about/versions/14/changes/schedule-exact-alarms
- When the permission is revoked, "your app stops, and all future exact alarms are canceled". **[documented]** https://developer.android.com/develop/background-work/services/alarms/schedule
- Google's testing guidance for this permission is manual: turn it off in Settings > Apps > Special app access and observe. **[documented]** https://developer.android.com/about/versions/14/changes/schedule-exact-alarms
- Neither test phone exercises the Android 14 default-deny path (Android 9 has no such permission; Android 13 is below 14). An emulator on API 34+ is needed for that. **[inference]**
- `POST_NOTIFICATIONS` (Android 13+): Google gives `adb shell pm revoke/grant` and `pm clear-permission-flags` sequences to simulate fresh install and upgrade cases. **[documented]** https://developer.android.com/develop/ui/views/notifications/notification-permission
- `GrantPermissionRule` grants runtime permissions in instrumented tests; it cannot revoke ("Attempting to do so will crash the Instrumentation process"). For API 28+ the docs point to `grantRuntimePermission`. **[documented]** https://developer.android.com/reference/androidx/test/rule/GrantPermissionRule
- UI Automator 2.4 has `watchFor(PermissionDialog) { clickAllow() }` for real permission dialogs. **[documented]** https://developer.android.com/training/testing/other-components/ui-automator
- `SCHEDULE_EXACT_ALARM` is special app access, not a runtime permission, so `GrantPermissionRule` does not apply. Whether `adb shell appops set <pkg> SCHEDULE_EXACT_ALARM allow` works was not confirmed by any source. **[inference]**

### On-device checks (manual or scripted with adb)

- Force Doze: `adb shell dumpsys deviceidle force-idle`, then `unforce` and `dumpsys battery reset`. App Standby: `dumpsys battery unplug` + `am set-inactive <pkg> true`. **[documented]** https://developer.android.com/training/monitoring-device-state/doze-standby
- In Doze, `setExact()` alarms are deferred; `setExactAndAllowWhileIdle()` fires but not "more than once per nine minutes, per app"; `setAlarmClock()` alarms "continue to fire normally". **[documented]** same URL.
- That nine-minute limit matters if several Alerts and Pings land close together; the planner should be tested to coalesce them. **[inference]**
- `adb shell dumpsys alarm` lists pending alarms (seen as a manual check in an AOSP commit). **[community]** https://gitlab.e.foundation/e/os/android_frameworks_base/-/commit/4d56d13e01d2f752e7c6f30ad7c09c7973e32d69
- `NotificationManager.getActiveNotifications()` can be called from an instrumented test to assert that a notification was actually posted. **[inference]**
- The Doze adb commands only exercise AOSP Doze. MIUI and One UI add their own battery managers; no official doc covers testing them. **[inference]**

## 8. Glance widgets (hard part)

- `glance-testing` + `glance-appwidget-testing` (1.2.0) provide `runGlanceAppWidgetUnitTest { provideComposable { … }; onNode(hasTestTag("…")).assertHasText(…) }`. **[documented]** https://developer.android.com/develop/ui/compose/glance/testing
- "The test doesn't render the composables under test, so it doesn't let you perform clicks." It can assert click actions with matchers. **[documented]** same URL.
- Matchers in the appwidget package: `hasStartActivityClickAction`, `hasRunCallbackClickAction`, `hasSendBroadcastAction`, `hasStartServiceAction`, `isChecked`/`isNotChecked`, progress-indicator matchers. None mention `AndroidRemoteViews` or `Chronometer`. **[documented]** https://developer.android.com/reference/kotlin/androidx/glance/appwidget/testing/unit/package-summary
- Set size with `setAppWidgetSize` (default 349×455 dp), and `setContext` (e.g. from Robolectric) if the composable reads `LocalContext`. Default timeout 1 s. **[documented]** https://developer.android.com/develop/ui/compose/glance/testing
- The test environment builds a tree of Glance emittables (`RemoteViewsRoot`), not RemoteViews or Views. **[source]** https://android.googlesource.com/platform/frameworks/support/+/androidx-main/glance/glance-appwidget-testing/src/main/java/androidx/glance/appwidget/testing/unit/GlanceAppWidgetUnitTestEnvironment.kt
- So an `AndroidRemoteViews` node is opaque: the test can find the node (e.g. by tag) but cannot see the `Chronometer`'s base time or countdown flag inside the platform `RemoteViews`. **[inference]** from the source above.
- Workaround: keep the `RemoteViews` construction in its own function (`buildChronometerRemoteViews(deadline, now, zone)`) and test it under Robolectric by calling `apply(context, parent)` and reading the resulting `Chronometer`. Untested. **[inference]**
- Glance also exposes `GlanceAppWidget.compose()` ("to make unit testing easier") and `runComposition` (a flow of `RemoteViews`), which could feed the same Robolectric check. **[documented]** https://developer.android.com/jetpack/androidx/releases/glance
- Robolectric has `ShadowAppWidgetManager` and `ShadowAppWidgetHost(View)`, but no `Chronometer` shadow in the package list. **[tool docs]** https://robolectric.org/javadoc/latest/org/robolectric/shadows/package-summary.html
- Roborazzi's README does not mention Glance or widgets. **[tool docs]** https://github.com/takahirom/roborazzi
- `GlanceAppWidgetReceiver.ACTION_DEBUG_UPDATE` forces a widget update from adb "on rooted devices and emulators". **[documented]** https://developer.android.com/jetpack/androidx/releases/glance
- On a device, UI Automator can reach the home screen and other apps, so a test could add the widget and read its text. Launchers differ (Pixel launcher on emulators, MIUI launcher, One UI launcher), and adding a widget is a drag gesture through launcher UI. Expect flakiness; do it manually. **[inference]**
- Whether the real launcher keeps ticking the `Chronometer` (and stops at zero or goes negative as intended) can only be seen on the two phones. **[inference]**

## 9. Live wallpaper (hard part)

- No Robolectric shadow for `WallpaperService` or its `Engine` was found; `ShadowWallpaperManager` exists (`setWallpaperComponent` "only caches the live wallpaper info in the memory", `getWallpaperInfo`). **[tool docs]** https://robolectric.org/javadoc/latest/org/robolectric/shadows/package-summary.html, https://robolectric.org/javadoc/4.15/org/robolectric/shadows/ShadowWallpaperManager.html
- No official Android testing doc covers `WallpaperService`. **[inference]** (none found while searching developer.android.com).
- ATD emulator images remove `WallpaperPicker` and `WallpaperCropper` and run headless with hardware rendering disabled. Use a normal (`aosp`/`google`) image for any wallpaper test. **[documented]** https://developer.android.com/studio/test/gradle-managed-devices

Recommended shape **[inference]**:

1. Make the `Engine` a thin shell: it owns the `SurfaceHolder`, visibility callbacks and the tick loop.
2. Move drawing into `WallpaperRenderer.draw(canvas: Canvas, size, pinned: List<PinnedCountdownUi>, now: Instant, zone: ZoneId)`.
3. Move "what to show" into a pure function: which up-to-3 **Pinned Countdowns**, their text for time remaining or Time elapsed. Unit test it.
4. Screenshot the renderer: under Robolectric `@GraphicsMode(NATIVE)`, create a `Bitmap`, wrap it in a `Canvas`, call `draw`, and compare with Roborazzi. Cover 0, 1, 2, 3 Pinned Countdowns, Time's up, long titles, dark/light wallpapers.
5. Test the tick loop's scheduling (start on visible, stop on invisible, redraw once per second) with `runTest` virtual time and a fake clock, behind an interface the Engine calls.
6. Leave the rest (lock-screen visibility, OEM wallpaper handling, battery use) to the manual plan.

## 10. End-to-end tests and device coverage

### Tools

- **UI Automator 2.4.1** (stable 2026-11-04): new Kotlin DSL `uiAutomator { startApp(…); onElement { textAsString() == "…" }.click() }`, built-in waits, `watchFor(PermissionDialog)`, screenshots. It tests "from outside of the app's process" and works with system UI and other apps. **[documented]** https://developer.android.com/jetpack/androidx/releases/test-uiautomator, https://developer.android.com/training/testing/other-components/ui-automator
- **Espresso 3.7.0** (androidx.test 1.7.0, July 2025) is for View-based UIs; Compose uses its own test APIs. Next alphas raise minSdk to 24 (fine for 28). **[documented]** https://developer.android.com/jetpack/androidx/releases/test, https://developer.android.com/develop/ui/compose/testing
- **Maestro**: open source (Apache 2.0), YAML flows, drives apps "through the platform's accessibility layer"; Maestro Cloud is paid. Docs pages read did not state whether it handles the notification shade or launcher. **[tool docs]** https://raw.githubusercontent.com/mobile-dev-inc/maestro/main/README.md, https://docs.maestro.dev/
- **Right-sized:** a few UI Automator smoke tests (create a Countdown, see it, grant notification permission). Skip Maestro; it adds a second test language for little gain at this size. **[inference]**

### Device coverage

| Option | What you get | Limits |
|---|---|---|
| Emulators / Gradle Managed Devices | AGP creates and boots emulators; API 27+; device groups; ATD images for speed; FTL devices via plugin. **[documented]** https://developer.android.com/studio/test/gradle-managed-devices | AOSP/Google images only, no MIUI or One UI. **[inference]** ATD screenshot tests that need hardware rendering are unsupported. **[documented]** same URL |
| Firebase Test Lab | Spark (free): 15 runs/day (10 virtual, 5 physical). Blaze: $1/h virtual, $5/h physical after a daily free allowance. **[tool docs]** https://firebase.google.com/docs/test-lab/usage-quotas-pricing | Full device catalog only via console or `gcloud firebase test android models list`; Xiaomi availability not confirmed. **[tool docs]** https://firebase.google.com/docs/test-lab/android/available-testing-devices |
| Samsung Remote Test Lab | Free sign-up; remote control of real Galaxy devices in a web client; latest devices (S26, Z Fold8/Flip8) listed. **[tool docs]** https://developer.samsung.com/remotetestlab | Manual, not CI. ADB access ("Remote Debug Bridge") is mentioned only in a newsletter snippet. **[tool docs]** https://developer.samsung.com/sdp/news/en/2026/07/29/july-2026-samsung-dev-insight. Developer-forum complaints about lag exist. **[community]** https://forum.developer.samsung.com/t/samsung-remote-test-lab-lag-disaster-looks-abandoned/41429 |
| The two real phones | Real MIUI (Android 9) and One UI (Android 13), real launchers, real battery managers. | Manual; no CI. |

## 11. CI on GitHub Actions

- Standard Linux runners: public repo 4 CPU / 16 GB; private repo 2 CPU / 8 GB; 14 GB SSD. Linux runners support hardware acceleration for Android tools, which "makes running Android tests much faster". **[tool docs]** https://docs.github.com/en/actions/reference/runners/github-hosted-runners
- Cost: standard runners are free in public repos. GitHub Free gives $12/month of included compute for private repos; Linux 2-core is $0.006/min (≈2,000 min). Cache: 10 GB per repo. **[tool docs]** https://docs.github.com/en/billing/concepts/product-billing/github-actions
- Emulator in CI: `reactivecircus/android-emulator-runner@v2` on `ubuntu-latest`, after a udev rule that opens `/dev/kvm`; Ubuntu is "2-3 times faster" than macOS. AVD snapshot caching cuts boot time. **[tool docs]** https://github.com/ReactiveCircus/android-emulator-runner
- GMD in CI: pass `-Pandroid.testoptions.manageddevices.emulator.gpu=swiftshader_indirect` on servers without hardware rendering "such as GitHub Actions". **[documented]** https://developer.android.com/studio/test/gradle-managed-devices
- Gradle caching: `gradle/actions/setup-gradle@v6`; only the default branch writes the cache. Enhanced caching is proprietary but free for public repos and a "Free Preview" for private ones; `cache-provider: basic` is MIT and free everywhere. **[tool docs]** https://github.com/gradle/actions/blob/main/docs/setup-gradle.md
- Suggested pipeline **[inference]**:
  - Every push / PR: `./gradlew testDebugUnitTest verifyRoborazziDebug lint` on `ubuntu-latest` (no emulator). Minutes: a few per run.
  - Main branch or nightly: one emulator job (GMD or emulator-runner, API 34+ normal image) for Room and UI Automator smoke tests.
  - Private repo: the emulator job is the expensive part; run it nightly or on demand to stay inside the $12.

## What has no good automated testing story

- **OEM background kills and battery managers (MIUI, One UI).** No official tool reproduces them; emulators run stock Android. **[inference]**
- **Exact alarm delivery under Doze on real phones.** `dumpsys deviceidle force-idle` simulates AOSP Doze only; real-world timing on MIUI needs hours on the actual phone. **[inference]** built on https://developer.android.com/training/monitoring-device-state/doze-standby
- **The launcher ticking the `Chronometer` inside `AndroidRemoteViews`.** Glance unit tests do not render RemoteViews; launchers differ by vendor. **[source]** + **[inference]**
- **Live wallpaper on the lock screen.** No Robolectric shadow for `WallpaperService`; vendor lock screens differ; ATD images strip the wallpaper picker. **[tool docs]** + **[inference]**
- **Android 14+ default-deny of `SCHEDULE_EXACT_ALARM` on a physical phone.** Neither test phone runs Android 14+; use an emulator. **[inference]**
- **Pixel-exact screenshots across Windows (dev) and Linux (CI).** Rendering differs by OS and CPU architecture. **[tool docs]** https://github.com/takahirom/roborazzi

## Recommendation

**Stack (all JUnit 4):** kotlinx-coroutines-test, Turbine, hand-written fakes, Robolectric 4.18.x, Compose UI test v2 APIs, glance-appwidget-testing 1.2.0, Roborazzi, UI Automator 2.4.1, androidx.test / room-testing for the few instrumented tests. No mocking library, no Paparazzi, no Maestro, no JUnit 5. **[inference]**

**Design for it:** inject `Clock` + `ZoneId` and coroutine dispatchers; put scheduling, state and display rules in pure Kotlin; keep `WallpaperService.Engine`, `GlanceAppWidget`, `BroadcastReceiver`s and `AlarmManager` calls as thin shells. **[inference]**

**On every commit in CI (free `ubuntu-latest`):**

- Pure unit tests (time, calendar months, DST, Countdown states, Alert/Ping planning).
- Robolectric tests: Compose screens, Glance content, alarm scheduling, notification building, receivers.
- Roborazzi verify: key screens, widget layouts, wallpaper renderer frames.
- Lint.

**Nightly or before release (CI emulator):** Room DAO and migration tests; 2–3 UI Automator smoke flows on an API 34+ image (covers the exact-alarm default-deny path).

**Manually on the two phones before each release (written checklist):**

- Xiaomi, Android 9 (MIUI): Alerts and Pings arrive on time with screen off for hours; after reboot; after swiping the app away; with MIUI battery saver on.
- Samsung, Android 13 (One UI): same, plus `POST_NOTIFICATIONS` grant/deny flows (adb sequences from the docs) and exact-alarm special app access off/on.
- Both: wallpaper visible and ticking on lock screen and home screen, 1–3 Pinned Countdowns, Time's up and Time elapsed display; widget added to the vendor launcher, Chronometer ticking down, tap actions; a deadline crossing while the phone sleeps; changing time zone and toggling automatic time.
- Both: `adb shell dumpsys deviceidle force-idle` run with a Ping due, then check delivery.

## Not established

- Whether Robolectric's `ShadowSystemClock` also changes `java.time.Instant.now()` / `Clock.systemUTC()` (the javadoc mentions only `System.currentTimeMillis()` and `SystemClock`), and how `robolectric.useRealWallClock` will change this.
- Whether a `WallpaperService.Engine` can be created and driven under Robolectric at all (no shadow found; no example found).
- Whether `RemoteViews.apply()` under Robolectric yields an inspectable `Chronometer` with the right base and countdown flag.
- Whether Roborazzi can capture a raw `Bitmap` directly (one part of its README lists Bitmap; the rest only shows Compose and View captures).
- The exact `adb shell appops` command (if any) to toggle `SCHEDULE_EXACT_ALARM` for scripted tests; Google documents only the Settings toggle.
- Whether Firebase Test Lab offers any Xiaomi physical devices, and which Samsung models and API levels are current.
- Samsung Remote Test Lab's current cost model, session length and ADB support (only a landing page and newsletter snippets were read).
- Whether Maestro can drive the notification shade and launcher on Android.
- An official DataStore testing guide (none found; only community posts).
- A host-side (JVM) Room test setup for an Android-only module without moving the data layer to KMP.
- Release years for several GitHub release entries (Robolectric 4.18/4.19-beta-1, Roborazzi 1.82.0, Paparazzi 2.0.0-alpha06, MockK 1.14.13), which the pages show without a year.

## Open questions

1. Will the repo be public (free CI with 4-CPU runners) or private ($12/month of compute, 2-CPU runners)?
2. Does `setExactAndAllowWhileIdle()` (with its nine-minute limit in Doze) suffice for Alerts and Pings, or is `setAlarmClock()` needed? Only measuring on the Xiaomi under MIUI can settle how late alarms arrive.
3. Does MIUI on the Xiaomi (Android 9) kill the live wallpaper or the alarm receiver when the app is swiped away or "battery saver" is on? Device only.
4. Does the MIUI launcher and the One UI launcher keep ticking a counting-down `Chronometer` in a widget, and what does it show at and after zero (Time's up)? Device only.
5. Is the live wallpaper actually drawn on the lock screen on both phones, or do MIUI/One UI substitute their own lock-screen wallpaper? Device only.
6. Will the developer accept recording screenshots only on CI (Linux) and never locally on Windows?
7. Will WorkManager be used at all, or do alarms plus receivers cover every background need?
8. Should an API 34+ emulator job be part of CI from the start, to cover the exact-alarm default-deny path that neither phone exercises?
