# Home-screen widgets: how to build them and how often they can update

Research for issue #5. Researched 2026-12-04 against Android 9 (API 28) through the current platform.

Every claim carries one of these labels:

- **[documented]**: stated in official Android, AndroidX, Samsung or Xiaomi documentation.
- **[source]**: read from AOSP or AndroidX source code; not stated in the docs.
- **[community]**: reported by developers or users only; no primary source found.
- **[inference]**: my reasoning from the above; not tested on a device.

## Answer

**Build both widgets with Jetpack Glance 1.2.0, and embed a platform `Chronometer` through Glance's `AndroidRemoteViews` interop for the part of the display that ticks.** Glance is stable, its minimum API level (23) is below the app's (28), and it is the path the Android docs now steer Compose apps towards. It has no ticking component of its own, so the live part has to be a classic `RemoteViews` layout either way. If a device spike shows the interop misbehaving, plain `RemoteViews` for the whole widget is a sound fallback: both widgets are a few text rows, and nothing below depends on Glance.

**How current the time can be depends on what is shown:**

- **Clock-style time ("52:04:10", "04:10") is current to the second with no app wake-ups.** A `Chronometer` in countdown mode ticks inside the launcher process. It can only show `MM:SS` or `H:MM:SS`, optionally wrapped in fixed text. It cannot show days.
- **Worded time ("2 days 4 hours") is only as current as the app's last update.** Nothing in the platform lets a widget recompute such text on its own. The app must be woken to redraw it, and Android limits how often and how punctually that happens: 30 minutes at best for the built-in widget schedule, 15 minutes for WorkManager, and inexact alarms that can be late by minutes to an hour. Per-minute redraws are possible only with exact alarms, and the docs warn against updating every minute.

**A display that stays truthful within those limits:** show worded time in units that change at most once an hour while the deadline is more than a day away, and switch to a ticking `Chronometer` for the final day. Schedule one app update at each hour boundary and one at the deadline itself (for **Time's up**, or to restart a **Repeating Countdown**). The widget is then exact in the final day and at worst one hour-step behind before that.

**Three things only a real device can settle** before this is committed: whether a `Chronometer` inside Glance's `AndroidRemoteViews` keeps ticking cleanly across Glance updates; what the Xiaomi (Android 9) and Samsung (Android 13) launchers do with in-app pinning and with reconfiguring a placed widget; and whether Xiaomi's background restrictions block the app's scheduled updates. See the last section.

## 1. Glance versus classic RemoteViews

### What each is

- A classic widget is an `AppWidgetProvider` broadcast receiver that builds a `RemoteViews` object from an XML layout and hands it to `AppWidgetManager`. **[documented]** https://developer.android.com/develop/ui/views/appwidgets
- Glance is a Compose-runtime library that translates its own composables into `RemoteViews`. It is "restricted by the limitations of `AppWidgets` and `RemoteViews`" and "uses different composables from the Jetpack Compose UI". **[documented]** https://developer.android.com/develop/ui/compose/glance/create-app-widget
- Glance is "not directly interoperable with other existing Jetpack Compose UI elements". The app's own Compose components cannot be reused inside a widget. **[documented]** https://developer.android.com/develop/ui/compose/glance

### Glance release and minimum API level

- Latest stable is **1.2.0**; latest alpha is **1.3.0-alpha02** (July 1, 2026). The releases page dates 1.2.0 as August 26, 2026 and 1.2.0-rc01 as December 3, 2025. **[documented]** https://developer.android.com/jetpack/androidx/releases/glance
- 1.2.0-beta01 notes: "Moving the default `minSdk` from API 21 to API 23". So Glance 1.2.0 requires API 23 or higher, which the app's API 28 floor satisfies. **[documented]** same page
- I found no explicit `minSdk` line in the `glance-appwidget` build file; it inherits the AndroidX default. **[source]** https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/glance/glance-appwidget/build.gradle
- The Glance overview page still carries the note "Jetpack Glance is in active development". **[documented]** https://developer.android.com/develop/ui/compose/glance
- 1.3.0-alpha builds against API 37 and needs Android Gradle Plugin 9.2.0 or higher. That applies to the alpha only. **[documented]** releases page

### Comparison

| Concern | Glance 1.2.0 | Classic RemoteViews |
|---|---|---|
| Minimum API | 23 **[documented]** | Any; countdown-mode `Chronometer` needs 24 **[documented]** |
| UI code | Kotlin composables (`Box`, `Row`, `Column`, `Text`, `Image`, `LazyColumn`, buttons, `Scaffold`) **[documented]** | XML layouts plus `RemoteViews` setter calls **[documented]** |
| Ticking countdown | No `Chronometer` or `TextClock` composable exists in the public API. Use `AndroidRemoteViews` to embed an XML layout containing one. **[source]** for the absence, **[documented]** for the interop | `Chronometer` directly **[documented]** |
| How an update runs | Each update starts a WorkManager worker that composes and sends `RemoteViews`. The composition then stays alive "for about 45 seconds". **[source]** | Synchronously in the receiver's `onUpdate`, or anywhere in the app via `AppWidgetManager.updateAppWidget` **[documented]** |
| Responsive sizes | `SizeMode.Single`, `Responsive`, `Exact`, with a fallback Glance applies itself before Android 12 **[documented]** | `RemoteViews(Map<SizeF, RemoteViews>)` is API 31+. Below that, read the size options and choose a layout by hand. **[documented]** |
| Per-widget state | Built in: a DataStore-backed state per `GlanceId` **[documented]** | The app stores its own map keyed by `appWidgetId` |
| Fonts | System font families only; "custom fonts in apps aren't supported" **[documented]** | Same underlying limit: only views and attributes `RemoteViews` supports |
| Extra dependencies | Compose runtime and WorkManager **[source]** | None |

Sources for the table:

- Glance composables, size modes, fonts: https://developer.android.com/develop/ui/compose/glance/build-ui **[documented]**
- `AndroidRemoteViews`: "Perhaps you have already implemented a feature without Glance, or the feature is not yet available or possible with the current Glance API. For these situations, Glance provides `AndroidRemoteViews`." https://developer.android.com/develop/ui/compose/glance/interoperability **[documented]**
- No `Chronometer` or `TextClock` in the Glance public API: I searched the published API files and found neither. https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/glance/glance-appwidget/api/current.txt and https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/glance/glance/api/current.txt **[source]**
- Glance update path: `SessionManager.startSession` enqueues a `OneTimeWorkRequest` per widget; `SessionWorker` defaults are `initialTimeout = 45.seconds`, `additionalTime = 5.seconds`, `idleTimeout = 5.seconds`. https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/glance/glance/src/main/java/androidx/glance/session/SessionManager.kt and https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/glance/glance/src/main/java/androidx/glance/session/SessionWorker.kt **[source]**
- The `provideGlance` KDoc says the same: it "is run in the background as a `CoroutineWorker`", and after `provideContent` "the composition continues to run and recompose for about 45 seconds". https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/glance/glance-appwidget/src/main/java/androidx/glance/appwidget/GlanceAppWidget.kt **[source]**
- An experimental `UpdateStrategy.IMMEDIATE` ("run without WorkManager") exists on the main branch but is absent from the 1.2.0-beta01 API file, so treat it as 1.3-alpha only. https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/glance/glance-appwidget/src/main/java/androidx/glance/appwidget/updatestrategy/UpdateStrategy.kt **[source]**

### Limits that matter here

- **Glance cannot tick by itself.** A loop inside the composition only runs while the session is alive, roughly 45 seconds after each update. It is not a way to keep a home-screen countdown moving. **[source]**, links above
- **Every Glance update goes through WorkManager in 1.2.0.** WorkManager runs on JobScheduler, and jobs do not run while the device is in Doze. **[documented]** https://developer.android.com/training/monitoring-device-state/doze-standby. A Glance update requested while the device is dozing will therefore land later than a direct `RemoteViews` update made in a broadcast receiver. **[inference]** This matters little for a widget, since nobody is looking at it while the device dozes.
- **`updateAppWidgetState` alone does not redraw.** "Always call `update` or `updateAll` after `updateAppWidgetState` completes." **[documented]** https://developer.android.com/develop/ui/compose/glance/create-app-widget
- **`RemoteViews` supports a fixed set of views.** Layouts: `AdapterViewFlipper`, `FrameLayout`, `GridLayout`, `GridView`, `LinearLayout`, `ListView`, `RelativeLayout`, `StackView`, `ViewFlipper`. Widgets: `AnalogClock`, `Button`, `Chronometer`, `ImageButton`, `ImageView`, `ProgressBar`, `TextClock`, `TextView`. From API 31: `CheckBox`, `RadioButton`, `RadioGroup`, `Switch`. "Descendants of these classes are not supported." **[documented]** https://developer.android.com/reference/android/widget/RemoteViews
- **A Chronometer inside `AndroidRemoteViews` is the suggested Glance workaround**, according to a Kotlin Slack thread that came up in search. I could not open the thread itself (the site returned errors), so this rests on a search excerpt. **[community]** https://slack-chats.kotlinlang.org/t/16929680/can-we-create-a-widget-in-jetpack-glance-and-update-it-frequ
- I found no primary source that says how a `Chronometer` embedded this way behaves when Glance re-sends the widget. That is an open question below.

## 2. How often a widget can update, and ways to keep a countdown current

### The rules

- `updatePeriodMillis` "doesn't support values of less than 30 minutes"; 0 disables it. The docs recommend "no more than once an hour". **[documented]** https://developer.android.com/develop/ui/views/appwidgets/advanced and https://developer.android.com/develop/ui/compose/glance/create-app-widget
- The system enforces this: `MIN_UPDATE_PERIOD = 30 * 60 * 1000`, scheduled with `setInexactRepeating(AlarmManager.ELAPSED_REALTIME_WAKEUP, …)`. It is identical in Android 9, Android 13 and the current main branch. So it is inexact, and it wakes the device. **[source]** https://android.googlesource.com/platform/frameworks/base/+/refs/heads/pie-release/services/appwidget/java/com/android/server/appwidget/AppWidgetServiceImpl.java and the same path under `android13-release` and `main`
- The app may call `updateAppWidget` at any time while it is running; there is no documented rate limit on that call. "You can call these methods from anywhere in your app." **[documented]** https://developer.android.com/develop/ui/views/appwidgets/advanced
- When the app is not awake, Glance's guide lists three options: `updatePeriodMillis` "up to once every 30 minutes", WorkManager "such as every 15 minutes", or a broadcast. It adds: "Avoid updating your widget every minute when the app isn't awake, as frequent updates drain your users' battery." **[documented]** https://developer.android.com/develop/ui/compose/glance/glance-app-widget
- The widget quality guidelines class a widget as low quality if its "content is consistently stale or untimely". **[documented]** https://developer.android.com/docs/quality-guidelines/widget-quality

### Ways to keep a countdown current

| Mechanism | Runs in | Finest cadence | What it can show | Limits | Status |
|---|---|---|---|---|---|
| `Chronometer`, countdown mode | Launcher process; the app stays asleep | Every second while the widget is visible | `MM:SS` or `H:MM:SS`, optionally inside fixed text | No days. Base is in the time-since-boot clock, so it must be recomputed after a reboot or a clock change. Runs past zero into negative time unless the app intervenes. Countdown mode is API 24+. | **[documented]** + **[source]** |
| `TextClock` | Launcher process | Every minute or second | The current date and time only | It is a clock, not a countdown. | **[documented]** |
| `updatePeriodMillis` | System wakes the app | 30 minutes, inexact | Anything | Wakes the device. Docs recommend hourly at most. | **[documented]** + **[source]** |
| WorkManager periodic work | App | 15 minutes | Anything | "Execution may be delayed because WorkManager is subject to OS battery optimizations, such as doze mode." | **[documented]** |
| Inexact alarm (`set`, `setWindow`) | App | A one-off at a chosen time, delivered late | Anything | API 31+: `set()` fires "within one hour" of the trigger. Apps targeting 31+: `setWindow` windows under 10 minutes are raised to 10 minutes. Deferred during Doze. | **[documented]** |
| Exact alarm (`setExact…`) | App | To the minute | Anything | Needs the "Alarms & reminders" access (below). In Doze, at most one allow-while-idle alarm per nine minutes per app. | **[documented]** |
| Repeating alarm | App | Never exact; 60-second floor | Anything | "On Android 4.4 (API level 19) and higher, all repeating alarms are inexact." | **[documented]** + **[source]** |
| `ACTION_TIME_TICK` broadcast | App, only while its process is already alive | Every minute | Anything | "You cannot receive this through components declared in manifests." Useless once the process is gone. | **[documented]** |
| Glance session recomposition | App (WorkManager worker) | Continuous for about 45 seconds after an update | Anything | Ends when the session times out. | **[source]** |

Sources for the table, where not already given:

- WorkManager: "Periodic work has a minimum interval of 15 minutes." https://developer.android.com/reference/androidx/work/PeriodicWorkRequest **[documented]**
- Alarms, inexact and exact, alarm types, permissions: https://developer.android.com/develop/background-work/services/alarms/schedule **[documented]**
- Doze: "Neither `setAndAllowWhileIdle()` nor `setExactAndAllowWhileIdle()` can fire alarms more than once per nine minutes, per app." Standard alarms are deferred "to the next maintenance window". https://developer.android.com/training/monitoring-device-state/doze-standby **[documented]**
- The 60-second repeating floor and 5-second minimum lead time: `DEFAULT_MIN_INTERVAL = 60 * 1000`, `DEFAULT_MIN_FUTURITY = 5 * 1000` in Android 9. https://android.googlesource.com/platform/frameworks/base/+/refs/heads/pie-release/services/core/java/com/android/server/AlarmManagerService.java **[source]**
- `ACTION_TIME_TICK` Javadoc: https://android.googlesource.com/platform/frameworks/base/+/refs/heads/pie-release/core/java/android/content/Intent.java **[source]** (the Javadoc that the reference page is generated from)

### Chronometer in detail

- It is a supported `RemoteViews` widget (list above) and carries the `@RemoteView` annotation. **[documented]** + **[source]**
- `RemoteViews.setChronometer(viewId, base, format, started)` is API 1; `setChronometerCountDown(viewId, isCountDown)` is API 24. Both are available on API 28. **[documented]** https://developer.android.com/reference/android/widget/RemoteViews
- **Format.** "By default it will display the current timer value in the form "MM:SS" or "H:MM:SS", or you can use `setFormat` to format the timer value into an arbitrary string." The format string is shown "with the first "%s" replaced by the current timer value in "MM:SS" or "H:MM:SS" form". **[documented]** https://developer.android.com/reference/android/widget/Chronometer
- **So it cannot show "2 days 4 hours".** The only variable part is the clock-style value. Text around it is fixed ("%s left" works; "2 days" cannot be computed by the view). **[documented]**
- **Hours are not capped.** The value comes from `DateUtils.formatElapsedTime`, which divides into hours, minutes and seconds only. Two days and four hours displays as `52:04:10`; thirty days displays as `720:00:00`. **[source]** https://android.googlesource.com/platform/frameworks/base/+/refs/heads/pie-release/core/java/android/text/format/DateUtils.java
- **It ticks in the host, once a second, only while visible.** `updateRunning()` runs the tick only when `mVisible && mStarted && isShown()`, re-posting itself every 1000 ms. The view lives in the launcher, so the app's process is not involved. **[source]** https://android.googlesource.com/platform/frameworks/base/+/refs/heads/pie-release/core/java/android/widget/Chronometer.java
- **The base is in the time-since-boot clock.** `setBase` takes "the `SystemClock.elapsedRealtime()` time base". To count down to a deadline, the app sets `base = elapsedRealtime() + (deadline − currentTimeMillis())`. **[documented]** for the time base; the formula is **[inference]**
- **That base goes stale in two cases**, and the app must push a fresh one:
  - After a reboot, since time-since-boot restarts. The system sends `ACTION_APPWIDGET_UPDATE` to every provider that has widgets when the user unlocks after boot (`onUserUnlocked` → `sendUpdateIntentLocked`). **[source]** `AppWidgetServiceImpl.java`, link above
  - After the wall clock or time zone changes. `android.intent.action.TIME_SET` and `ACTION_TIMEZONE_CHANGED` are on the list of broadcasts an app may still declare in its manifest. **[documented]** https://developer.android.com/develop/background-work/background-tasks/broadcasts/broadcast-exceptions
- **It does not stop at zero.** In countdown mode, once the deadline passes the code negates the value and shows it through a "negative duration" string, so the widget shows a negative value that counts upwards until the app replaces it. (I did not check the exact text of that string resource.) The app must push an update at the deadline to show **Time's up** or to restart a **Repeating Countdown**. **[source]** `Chronometer.java`, `updateText()`
- **Behaviour is the same on Android 9 and Android 13.** The two files differ only in inspection annotations. The current main branch rounds differently and aligns ticks to second boundaries; I did not establish which release first shipped that change. **[source]** compare `pie-release`, `android13-release` and `main` at the path above
- One unanswered community report describes a countdown `Chronometer` in a home-screen widget showing a wrong format on some devices. I could not open the question to read the details. **[community]** https://stackoverflow.com/questions/51619546/chronometer-in-home-screen-widget-wrong-count-down-format
- **An untested possibility.** The format string is passed to `java.util.Formatter` with the clock text as its one argument. Formatter precision on `%s` truncates, so `"%.2s min"` applied to `04:10` would yield `04 min`, giving a display that visibly changes once a minute with no app wake-up. The width of the hours part varies (`9:59:59` versus `10:00:00`), which makes this fragile above one hour. **[inference]** from `Chronometer.java`; no source documents it, and it needs a device test.

### TextClock in detail

- "`TextClock` can display the current date and/or time as a formatted string." Its options are a 12-hour pattern, a 24-hour pattern and a time zone. **[documented]** https://developer.android.com/reference/android/widget/TextClock
- Nothing in its API takes a target time or a duration, so it cannot show time remaining. **[documented]** by omission

### Exact alarms: the cost of minute-accurate worded text

- Apps targeting Android 12 or higher must hold `SCHEDULE_EXACT_ALARM` or, from API 33, `USE_EXACT_ALARM`, or `setExact…` throws `SecurityException`. **[documented]** https://developer.android.com/develop/background-work/services/alarms/schedule
- `SCHEDULE_EXACT_ALARM` is user-granted and "is not pre-granted to fresh installs of apps targeting Android 13 (API level 33) and higher". The person has to switch it on in system settings. **[documented]** same page
- `USE_EXACT_ALARM` is granted automatically but is "subject to" a Google Play policy with "limited use cases"; the page's examples of apps whose core function needs exact alarms are alarm clock and calendar apps. I did not establish whether a Countdown app qualifies. That belongs with the research on **Alerts**. **[documented]** for the restriction
- If the app ends up holding exact-alarm access for **Alerts**, the widget's hour-boundary and deadline updates can use it too. **[inference]**

### Background limits and widgets

- An app with a widget placed on a home screen is kept in the "active" standby bucket: `AppStandbyController` returns `STANDBY_BUCKET_ACTIVE` when `isBoundWidgetPackage` is true, in both Android 9 and Android 13. Stock Android therefore does not throttle such an app's jobs and alarms for being unused. **[source]** https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android13-release/apex/jobscheduler/service/java/com/android/server/usage/AppStandbyController.java and https://android.googlesource.com/platform/frameworks/base/+/refs/heads/pie-release/services/usage/java/com/android/server/usage/AppStandbyController.java
- Whether Samsung's and Xiaomi's own restrictions honour that is not established. See the launcher section.
- A broadcast receiver has about 10 seconds before the system treats it as unresponsive; longer work belongs in WorkManager. **[documented]** https://developer.android.com/develop/ui/views/appwidgets/advanced

## 3. Per-widget configuration

### Choosing a Countdown when placing a widget

- Declare an activity that accepts `android.appwidget.action.APPWIDGET_CONFIGURE` and name it in `android:configure` in the provider XML. The launcher starts it when the widget is added. **[documented]** https://developer.android.com/develop/ui/compose/glance/configuration
- The activity receives the new widget's id in `EXTRA_APPWIDGET_ID` and "must always return a result" that includes it. Set `RESULT_CANCELED` first, so that backing out makes the launcher drop the widget; set `RESULT_OK` when the person has chosen. **[documented]** same page
- "The system doesn't send the `ACTION_APPWIDGET_UPDATE` broadcast when a configuration activity is launched." The activity must trigger the first update itself. **[documented]** same page
- "In Android 11 (API level 30) or lower, this activity is launched every time the user adds the widget to their home screen." **[documented]** https://developer.android.com/develop/ui/views/appwidgets
- Each placed widget has its own id, so any number of single-Countdown widgets can each point at a different **Countdown**. The app stores which Countdown each id shows. In Glance, that is per-`GlanceId` state; Glance's own source advises storing your own identifier in that state rather than relying on the platform id. **[documented]** for state, **[source]** for the advice: https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/glance/glance-appwidget/src/main/java/androidx/glance/appwidget/GlanceAppWidgetManager.kt
- Ids change when widgets are restored from a backup; the system sends a restore broadcast mapping old ids to new. **[documented]** https://developer.android.com/reference/android/appwidget/AppWidgetManager
- When the chosen Countdown no longer exists, the widget needs an empty state: quality guideline WT-1 requires "a distinct use case or a call to action". **[documented]** https://developer.android.com/docs/quality-guidelines/widget-quality

### Changing it later

- Android 12 (API 31) and higher: add `android:widgetFeatures="reconfigurable"`. "Users can reconfigure their widget by touching & holding the widget and tapping the Reconfigure button." Adding `configuration_optional` as well skips the activity at placement and uses a default. **[documented]** https://developer.android.com/develop/ui/compose/glance/configuration
- "These options are only available starting in Android 12 (API level 31). You can specify them for previous versions of Android, but the system ignores them." **[documented]** same page
- The `reconfigurable` flag itself dates from API 28 and is described as a "hint to the widget host". **[documented]** https://developer.android.com/reference/android/appwidget/AppWidgetProviderInfo
- The AOSP launcher has the reconfigure button in its Android 12 resize frame and nothing equivalent in the Android 9 version of that file. **[source]** https://android.googlesource.com/platform/packages/apps/Launcher3/+/refs/heads/android12-release/src/com/android/launcher3/AppWidgetResizeFrame.java versus the same path under `pie-release`
- **On Android 9 there is therefore no system way to reconfigure a placed widget.** The app has to supply one: for example, a screen that lists placed widgets and lets the person pick a different Countdown for each, or simply removing and re-adding the widget. **[inference]**
- The top quality tier asks that a widget "uses system configuration instead of a custom widget settings entry point" (WS-4). An in-app route is still needed below Android 12. **[documented]** widget quality page

## 4. Resizing and responsive layouts

### Declaring sizes

| Attribute | Meaning | Since |
|---|---|---|
| `minWidth`, `minHeight` | Default size in dp; rounded up to whole cells | API 3 |
| `targetCellWidth`, `targetCellHeight` | Default size in cells; takes precedence where supported | API 31 |
| `resizeMode` | `horizontal`, `vertical`, both, or `none` | API 12 |
| `minResizeWidth`, `minResizeHeight` | Smallest usable size | API 14 |
| `maxResizeWidth`, `maxResizeHeight` | Recommended largest size | API 31 |

- Sources: https://developer.android.com/develop/ui/compose/glance/create-app-widget and https://developer.android.com/reference/android/appwidget/AppWidgetProviderInfo **[documented]**
- `targetCell*` "are ignored in Android 11 and lower, and can be ignored if the home screen doesn't support a grid-based layout". The docs recommend specifying both sets. **[documented]**
- On Android 11 and lower, the default size in cells is computed from `minWidth` and `minHeight` and "can vary depending on the device". **[documented]** https://developer.android.com/develop/ui/views/appwidgets/layouts
- Rough dp available for n × m cells on a Pixel 4: (73n − 16) × (118m − 16) in portrait. For example 2×1 is 130×102 dp and 4×2 is 276×220 dp. The docs present this as an estimate; "cell dimensions and automatic margins vary across devices". **[documented]** same page
- The top quality tier asks that the person can resize a widget "to 2x1 and at least two of these sizes: 1x1, 2x2, 4x2, 4x4" (WL-2). The standard tier asks for a defined minimum and maximum, and that the layout rearranges rather than scaling text linearly (WL-4). **[documented]** widget quality page

### Learning the actual size

- `OPTION_APPWIDGET_MIN_WIDTH`, `MIN_HEIGHT`, `MAX_WIDTH`, `MAX_HEIGHT` give a size range in dp; the docs say estimating from them "doesn't work in all situations". **[documented]** https://developer.android.com/develop/ui/views/appwidgets/layouts
- `OPTION_APPWIDGET_SIZES` (API 31) lists the exact sizes. "Providing the list of sizes is the launcher's responsibility. If the device has a launcher that doesn't support that field, the list of sizes might be empty or null." **[documented]** same page
- `RemoteViews(Map<SizeF, RemoteViews>)` (API 31) hands the launcher several layouts and lets it choose, without waking the app on resize. **[documented]** https://developer.android.com/reference/android/widget/RemoteViews

### What Glance adds

- `SizeMode.Single` (default): one layout; `LocalSize` is the minimum size from the provider XML.
- `SizeMode.Responsive(setOf(…))`: content is composed once per declared size and the system picks the best fit. "Before Android 12, the composable is called for each size at which the app widget may be displayed… For each size, the best view is chosen."
- `SizeMode.Exact`: recomposes on every size change. "The available size might differ depending on the launcher's implementation"; "in pre-Android 12 devices, the size calculation logic might not work in all situations".
- All **[documented]** https://developer.android.com/develop/ui/compose/glance/build-ui
- For these widgets, `SizeMode.Responsive` with two or three sizes per widget covers both test devices with one code path. **[inference]**

## Samsung and Xiaomi launcher differences

Neither vendor publishes documentation for how its phone launcher handles third-party widgets in the areas this ticket asks about. What exists is below; everything else is community-reported or unknown.

### Samsung One UI

- **Background limits [documented by Samsung].** Apps unused for about three days that harm system health become "sleeping apps", placed in Android's restricted bucket, which "limits Jobs, Alarms, and foreground services". Apps unused for longer (the page says 16 days, subject to change) become "deep sleeping apps", which "only become active when the user opens them" and otherwise cannot perform activities, including sending notifications or receiving updates. The person can exempt an app under "Never sleeping apps". https://developer.samsung.com/mobile/app-management.html
- That page does not mention widgets. Whether a placed widget keeps its app out of the sleeping lists on One UI is not established. A sleeping app would lose its scheduled widget updates; a `Chronometer` already on screen would keep ticking, since the launcher runs it. **[inference]**
- **[community]** dontkillmyapp.com describes "Put unused apps to sleep" as the main cause of missed background work on Samsung, and says the settings on Android 13 are "mostly the same" as Android 11. It does not mention widgets. https://dontkillmyapp.com/samsung
- **Placement, pinning and reconfiguring.** I found no Samsung developer documentation on whether One UI Home supports `requestPinAppWidget`, whether it launches the configuration activity for a pinned widget, or what its reconfigure affordance looks like. Samsung's support pages show a "Settings" entry on the long-press menu of Samsung's own widgets on recent One UI versions; I could not confirm that it is driven by the `reconfigurable` flag. **Not established.**
- A Google developer blog post on One UI 7 says it brings "an optimized widget experience" and advises making widgets resizable to the recommended sizes. It gives no Samsung-specific sizing rules. **[documented]** by Google: https://android-developers.googleblog.com/2025/04/widgets-take-center-stage-with-samsung-oneui7.html

### Xiaomi MIUI and HyperOS

- **Sizing [documented by Xiaomi].** Xiaomi's widget adaptation guide says a widget cannot read its actual display size. It recommends choosing between fixed layouts using `OPTION_APPWIDGET_MIN_WIDTH` or `OPTION_APPWIDGET_MAX_WIDTH`, and avoiding fixed heights in favour of `minHeight` and `maxHeight`. Its worked example gives a 4×2 widget 418 to 440 px of height on a 1080×2340 screen. https://dev.mi.com/xiaomihyperos/documentation/detail?pId=1585 (in Chinese; last updated 2024-10-17; read through a machine summary, so treat the figures with care)
- **Blank widgets after a restart [documented by Xiaomi].** The same guide says widgets can appear blank after the phone or the launcher restarts unless `initialLayout` is a proper loading layout that the first update then replaces. Same link.
- That guide sits on the HyperOS developer site and refers to a "Xiaomi widget technical specification and system capabilities" document that I could not retrieve. It names no MIUI versions. Whether it describes MIUI on Android 9 is not established.
- **Background limits [community].** dontkillmyapp.com places MIUI among the most restrictive Android skins, says there is no public documentation for its restrictions, and tells users to grant the app "Autostart" and set its battery saver to "No restrictions". It lists testing on MIUI 10 to 14 and does not mention widgets or HyperOS. https://dontkillmyapp.com/xiaomi
- **Widgets going stale [community].** Search results include user and developer reports of widgets on MIUI that stop updating unless Autostart is granted, and at least one report of a stale widget on HyperOS with Autostart granted. I found no primary source and did not verify any of them.
- **Pinning from inside the app [community].** One unanswered GitHub issue (February 2024) reports that the success callback of `requestPinAppWidget` never fires on Redmi devices, using Google's own sample. It gives no models or versions. https://github.com/android/user-interface-samples/issues/457
- Whether the MIUI launcher on Android 9 reports `isRequestPinAppWidgetSupported()` as true, and whether MIUI asks for an extra permission before an app can pin, is **not established**.

### Pinning a widget from inside the app: what stock Android guarantees

- `requestPinAppWidget` and `isRequestPinAppWidgetSupported` exist from API 26. "It's up to the launcher to accept this request." A `true` return means only that the launcher supports the feature, "not that the widget is pinned". It can be called only with a foreground activity or foreground service. **[documented]** https://developer.android.com/reference/android/appwidget/AppWidgetManager
- If the person accepts, the success callback fires with `EXTRA_APPWIDGET_ID`. If they decline or pinning fails, the app is not told. **[documented]** https://developer.android.com/develop/ui/views/appwidgets/discoverability and https://developer.android.com/develop/ui/compose/glance/pin-in-app
- Glance wraps this as `GlanceAppWidgetManager.requestPinGlanceAppWidget`, which can also supply a live preview. **[documented]** pin-in-app page
- Android's guidance to device makers: "Device implementers need to add an activity in their launcher" for `CONFIRM_PIN_APPWIDGET`, and "the `accept()` call should include the widget ID". The page does not say support is mandatory. **[documented]** https://source.android.com/docs/core/display/widgets-shortcuts
- **The AOSP launcher skips the configuration activity for a pinned widget.** `PinWidgetFlowHandler`: "No config activity is shown even if it is defined in widget config. And a callback is sent when the widget is bound." This is unchanged from Android 9 to the main branch. **[source]** https://android.googlesource.com/platform/packages/apps/Launcher3/+/refs/heads/pie-release/src/com/android/launcher3/dragndrop/PinWidgetFlowHandler.java
- So on launchers that follow AOSP, an in-app "add this Countdown to the home screen" flow must bind the Countdown itself when the success callback arrives. **[inference]**
- **A conflict between the docs and the source.** The official snippet builds the callback with `FLAG_IMMUTABLE` and says it "receives the ID of the newly pinned widget". The id is delivered as fill-in extras when the system sends the callback (`injectSendIntentSender(intentSender, extras)`), and `FLAG_IMMUTABLE` is defined to mean such fill-in "will be ignored". Whether an immutable callback actually receives the id needs a device test. **[source]** https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android13-release/services/core/java/com/android/server/pm/ShortcutService.java and https://android.googlesource.com/platform/frameworks/base/+/refs/heads/android13-release/core/java/android/app/PendingIntent.java

## Open questions that need a real device to settle

Test on both the Xiaomi (Android 9) and the Samsung (Android 13) unless noted.

1. **Chronometer inside Glance.** Does a `Chronometer` embedded with `AndroidRemoteViews` keep ticking without a visible jump or flicker when Glance re-sends the widget? If not, build the widgets in plain `RemoteViews`.
2. **Chronometer on each launcher.** Does a countdown-mode `Chronometer` render and tick correctly, including values over 24 hours such as `52:04:10`, and does it resume correctly after the screen has been off for hours?
3. **Past the deadline.** How late does the app's deadline update arrive in practice, and how does the negative count look in the meantime? This decides whether **Time's up** needs an exact alarm.
4. **Hour-boundary updates.** With inexact alarms only, how stale does worded text ("2 days 4 hours") get in ordinary use? With exact-alarm access granted, is it reliably on time?
5. **After a reboot and after a clock change.** Does each launcher show the loading layout and then a corrected widget? Does the Xiaomi deliver the post-boot update without Autostart granted?
6. **Xiaomi background limits.** With the app swiped away and Autostart off, do `updatePeriodMillis` updates and alarm-driven updates still arrive? Does a placed widget protect the app at all?
7. **Samsung sleeping apps.** After several days without opening the app, with a widget placed, does the app get listed as sleeping, and do its updates stop?
8. **Configuration on placement.** Does each launcher start the configuration activity when the widget is dragged from the picker, and remove the widget cleanly when the person backs out?
9. **Reconfiguring.** On the Samsung, what does the `reconfigurable` flag produce: where is the entry point and does it reopen the activity with the right id? On the Xiaomi, confirm there is none.
10. **Pinning from the app.** Does `isRequestPinAppWidgetSupported()` return true on each launcher? What does the confirmation look like? Is the configuration activity skipped, as on the AOSP launcher? Does the success callback arrive, and does it carry `EXTRA_APPWIDGET_ID` when the callback is immutable versus mutable?
11. **Sizes.** What default cell size does each launcher give for the chosen `minWidth` and `minHeight`, what do the size options report on the Xiaomi, and does `SizeMode.Responsive` pick sensible layouts on Android 9?
12. **Formatter truncation.** Does a format such as `"%.2s min"` produce a minute-only ticking display, as the source suggests?

### Not established by this research

- The Xiaomi widget technical specification referenced by its adaptation guide, and whether any Xiaomi guidance applies to MIUI on Android 9.
- Any Samsung documentation of One UI Home's handling of pinning, configuration or reconfiguration for third-party widgets.
- Whether a Countdown app qualifies for `USE_EXACT_ALARM` under Google Play policy.
- Which Android release first shipped the changed `Chronometer` rounding and tick alignment seen on the main branch.
- The content of two community pages I could not open (the Kotlin Slack thread and the Stack Overflow question cited above).
