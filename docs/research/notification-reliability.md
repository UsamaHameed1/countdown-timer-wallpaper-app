# Notification reliability: Alerts and Pings on stock Android, Samsung and Xiaomi

Research for issue #4, "How reliably can Alerts and Pings fire on Xiaomi and Samsung?". Researched on 2026-12-04. Scope: an on-device Android app (no backend), minimum Android 9 (API 28), published on Google Play.

Every claim carries one of these labels:

- **[Documented]**: stated in official Android, Google Play, Samsung or Xiaomi documentation.
- **[Source]**: read from the Android Open Source Project (AOSP) source code. A primary source, but not a published guarantee: values can differ per release and manufacturers can change them.
- **[Community]**: reported by developers or users (dontkillmyapp.com, forums, vendor blogs). No primary source exists.
- **[Inference]**: my own reasoning from the facts above. Not stated by any source.

## Answer

**Stock Android (Pixel, AOSP-like builds).** Alerts can be reliable to within about a minute, and hourly Pings can be reliable, on every version from 9 to 17. This takes four things: an exact alarm that is allowed to fire in Doze (`setExactAndAllowWhileIdle()`), the exact-alarm permission on Android 12 and later, the notification permission on Android 13 and later, and rescheduling every alarm after a reboot. Confidence: high, it is documented behaviour. The remaining stock risks are the person never opening the app (the "restricted" bucket after 8 days on Android 13+, hibernation after a few months), the person force-stopping the app, and the person denying a permission.

**Samsung (One UI).** The same as stock Android while the person uses the app regularly. Samsung adds its own layer: an app unused for about 3 days that Samsung judges to be hurting system health becomes a "sleeping app" with alarms restricted, and an app unused for 16 days becomes a "deep sleeping app" that cannot post notifications at all. Both are documented by Samsung. The person can prevent this by adding the app to "Never sleeping apps", and Samsung documents an intent that opens that list. With that exemption the app should behave like stock Android, but I found no Samsung statement that says so for alarms, so it needs a device test. Confidence: medium.

**Xiaomi (MIUI, HyperOS).** The least reliable of the three, and the least documented. Xiaomi publishes no developer documentation for its background restrictions. Community reports agree that with default settings an app that has been closed is not restarted by its alarms, so Alerts and Pings stop silently until the person opens the app again. The reported fix is for the person to enable "Autostart" for the app, set its battery saver to "No restrictions", and optionally lock it in the recent-apps screen. Even then some reports say notifications still arrive late. Confidence: low. Everything about Xiaomi here is community-reported and must be confirmed on the Android 9 test device.

**What it takes, in short:**

1. Schedule each Alert, and each next Ping, as a one-off exact alarm with `setExactAndAllowWhileIdle()`. Do not use repeating alarms or `WorkManager` for the timing.
2. Hold an exact-alarm permission on Android 12+. `SCHEDULE_EXACT_ALARM` is the safe choice under Play policy but the person must grant it on Android 14+. `USE_EXACT_ALARM` is granted automatically but Google Play may reject the app for declaring it (see below).
3. Ask for `POST_NOTIFICATIONS` on Android 13+. Without it nothing is shown.
4. Reschedule everything on boot, after an app update, on time or time-zone change, when the exact-alarm permission is granted, and every time the app is opened.
5. Use one alarm for the whole app that serves whichever Alert or Ping is due next. The Doze quota is per app, not per Countdown.
6. Offer Ping frequencies no shorter than 15 minutes. Hourly is safe. Anything under about 10 minutes cannot be kept while the phone is in Doze.
7. Detect Samsung and Xiaomi devices and walk the person through the vendor settings. On Xiaomi this step is required for the feature to work at all.

## 1. Scheduling options and what each guarantees

### The options

| Option | Timing when the phone is awake | In Doze | App Standby Bucket limits | Permission |
|---|---|---|---|---|
| `AlarmManager.set()` | Never early. On Android 12+ "within one hour of the supplied trigger time" unless battery saver or Doze applies | Deferred to the next maintenance window | Applies (see quota table) | None |
| `setWindow()` | Inside the window. Windows under 10 minutes are clipped to 10 minutes for apps targeting Android 12+ | Deferred to the next maintenance window | Applies | None |
| `setRepeating()`, `setInexactRepeating()` | Inexact since API 19. "The time between any two successive firings of the alarm may vary" | Deferred to the next maintenance window | Applies | None |
| `setAndAllowWhileIdle()` | Inexact, never early | Fires in Doze, rate-limited (see below) | Applies | None |
| `setExact()` | "Nearly precise" unless battery-saving measures are in effect | Deferred to the next maintenance window | Applies | Exact-alarm permission on Android 12+ |
| `setExactAndAllowWhileIdle()` | "Nearly precise" | Fires in Doze, rate-limited (see below) | Exempt in current AOSP when the app holds the permission; not exempt on Android 9 | Exact-alarm permission on Android 12+ |
| `setAlarmClock()` | Precise. "The system never adjusts their delivery time" | Fires. The system leaves Doze shortly before | Exempt | Exact-alarm permission on Android 12+ |
| `WorkManager` periodic work | Minimum interval 15 minutes. Run time "depends on the constraints ... and on the optimizations performed by the system" | Does not run. Waits for a maintenance window | Job quotas per bucket | None |
| `WorkManager` expedited work | Starts as soon as possible, limited by a quota | "Less likely" to be affected | Smaller quota per bucket | None |

Sources for the table:

- [Documented] Inexact alarms never fire early; Android 12+ fires `set()` "within one hour" unless battery saver or Doze applies; `setWindow()` minimum 10 minutes when targeting Android 12+; the three exact methods and their wording; all repeating alarms are inexact since API 19. https://developer.android.com/develop/background-work/services/alarms/schedule
- [Documented] In Doze the system "defers standard AlarmManager alarms, including `setExact()` and `setWindow()`, to the next maintenance window"; `setAndAllowWhileIdle()` and `setExactAndAllowWhileIdle()` fire in Doze; "alarms set with `setAlarmClock()` continue to fire normally. The system exits Doze shortly before those alarms fire"; `JobScheduler` does not run in Doze and "WorkManager uses JobScheduler internally, so WorkManager tasks don't run". https://developer.android.com/training/monitoring-device-state/doze-standby
- [Documented] `WorkManager` minimum repeat interval is 15 minutes; flex interval; expedited work and its quota. https://developer.android.com/develop/background-work/background-tasks/persistent/getting-started/define-work
- [Documented] `setAlarmClock()` is meant for an alarm the person is told about: "the system will typically also use the information supplied here to tell the user about this upcoming alarm". It "can be extremely expensive on battery use and should only be used for their intended purpose". https://developer.android.com/reference/android/app/AlarmManager
- [Source] Exemption from standby-bucket limits. Current AOSP exempts alarm-clock alarms and alarms carrying the full while-idle flag (`isExemptFromAppStandby`). That flag is kept only when an app targeting Android 12+ sets an exact while-idle alarm and holds the permission; inexact `setAndAllowWhileIdle()` gets the lower "compat" quota and stays subject to bucket limits. https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/apex/jobscheduler/service/java/com/android/server/alarm/AlarmManagerService.java
- [Source] On Android 9 only alarm-clock alarms were exempt from standby-bucket limits. `setExactAndAllowWhileIdle()` was not. https://android.googlesource.com/platform/frameworks/base/+/refs/heads/pie-release/services/core/java/com/android/server/AlarmManagerService.java

### How often a while-idle alarm may fire

The official pages give three different figures. Treat the strictest as the planning limit.

- [Documented] "Neither `setAndAllowWhileIdle()` nor `setExactAndAllowWhileIdle()` can fire alarms more than once per nine minutes, per app." https://developer.android.com/training/monitoring-device-state/doze-standby
- [Documented] With the screen off and Doze active: "While-idle alarms: Limited to 7 per hour". https://developer.android.com/topic/performance/power/power-details
- [Documented] "Under normal system operation, it will not dispatch these alarms more than about every minute ...; when in low-power idle modes this duration may be significantly longer, such as 15 minutes." https://developer.android.com/reference/android/app/AlarmManager
- [Source] Current AOSP defaults: 72 per hour for an exact while-idle alarm from an app targeting Android 12+ that holds the permission, 7 per hour otherwise. Android 9: one per 9 minutes while idle. Same two source files as above.

The limit is per app. [Inference] An app with several Countdowns must not set one alarm per Countdown per Ping; it should keep a single alarm for the earliest thing due and post everything due when it fires.

When a while-idle alarm fires, the app is exempt from power restrictions "for approximately 10 seconds" [Documented, AlarmManager reference]. That is enough to post a notification and set the next alarm from the broadcast receiver. No service or `WorkManager` job is needed for this app's work.

### App Standby Buckets

Introduced in Android 9. The system places each app in a bucket by how recently and how often it is used, and "every manufacturer can set their own criteria for how non-active apps are assigned to buckets" [Documented]. https://developer.android.com/topic/performance/appstandby

| Bucket | Alarms | Regular jobs (`WorkManager`) |
|---|---|---|
| Active | No limit | Up to 20 minutes per rolling hour (limit added in Android 16) |
| Working set | 10 per hour | 10 minutes per rolling 4 hours |
| Frequent | 2 per hour | 10 minutes per rolling 12 hours |
| Rare | 1 per hour | 10 minutes per rolling 24 hours |
| Restricted (Android 12+) | "One alarm per day, either an exact alarm or an inexact alarm" | Once per day, up to 10 minutes |

[Documented] https://developer.android.com/topic/performance/power/power-details. The page says the values are approximate and "subject to change in future Android releases". The limits do not apply while charging (except the restricted bucket), nor while the app is visible.

Facts that matter for this app:

- [Documented] On Android 13+ an app enters the **restricted** bucket when "the user doesn't interact with your app" for 8 days (45 days on Android 12). https://developer.android.com/topic/performance/appstandby
- [Documented] Exempt from the restricted bucket: apps granted `USE_EXACT_ALARM`, "apps with active widgets", and apps the person has set to "unrestricted" battery use. Same page.
- [Documented] "Apps that are on the Doze exemption list are exempted from the App Standby Bucket-based restrictions." Same page.
- [Documented] Apps holding `USE_EXACT_ALARM` "always stay in the WORKING_SET or lower standby bucket". The same is said of `SCHEDULE_EXACT_ALARM` only for apps that "target API TIRAMISU and below", which a new Play app cannot do. https://developer.android.com/reference/android/Manifest.permission
- [Documented] Tapping one of the app's notifications moves it to the active bucket. Swiping the notification away does not count. https://developer.android.com/topic/performance/appstandby
- [Source] Android 9 used delays instead of quotas: alarms from an app in the working set could be held up to 6 minutes, frequent 30 minutes, rare 2 hours. Only `setAlarmClock()` was exempt. Pie source file above.
- Conflict I could not resolve: the documentation says the restricted bucket allows one alarm per day "either an exact alarm or an inexact alarm", while current AOSP source exempts permission-backed exact while-idle alarms from all bucket limits. Needs a device test.

### Other documented things that stop scheduled work

- [Documented] **Person restricts the app's battery use** (Settings, app battery usage "Restricted"): alarm "execution is restricted". https://developer.android.com/topic/performance/power/power-details
- [Documented] **Battery saver**: inexact-alarm guarantees do not hold; "the device manufacturer determines the precise restrictions imposed". https://developer.android.com/about/versions/pie/power
- [Documented] **Hibernation**: an app targeting Android 11+ that the person does not interact with "for a few months" is hibernated. On Android 12+ its runtime permissions are reset (this includes the notification permission) and it "can't run jobs or alerts from the background". Interacting with a widget or tapping a notification counts as use; scheduling alarms does not. After hibernation the system does not reschedule anything. The app can ask the person to turn it off with `IntentCompat.createManageUnusedAppRestrictionsIntent()`. https://developer.android.com/topic/performance/app-hibernation
- [Documented] **Force stop**: on Android 15+ "the system also cancels all pending intents when the app enters the stopped state", and delivers `ACTION_BOOT_COMPLETED` when the person next launches the app. https://developer.android.com/about/versions/15/behavior-changes-all
- [Source] On all versions the alarm service removes an app's alarms when it is force-stopped (`ACTION_PACKAGE_RESTARTED`). AOSP `AlarmManagerService.java`, `UninstallReceiver`.

### What this means for Alerts and Pings

[Inference] `WorkManager` cannot carry either notification type: it does not run in Doze, its shortest period is 15 minutes with no fixed run time, and in the rare bucket it gets 10 minutes of run time a day. It remains useful only as a safety net (a daily job that re-checks that the next alarm is set).

[Inference] `setAlarmClock()` would be the most robust call, but it tells the person an alarm is set (the system surfaces the next alarm clock), so it is wrong for hourly Pings and questionable for Alerts. It is worth testing for Alerts on Xiaomi as a fallback.

[Inference] `setExactAndAllowWhileIdle()` with a one-off alarm that schedules its successor is the fit for both types. This is also the approach the reference prescribes for precise repetition: "it must use one-time exact alarms, rescheduling each time".

## 2. Exact-alarm permissions and Google Play policy

### Which Android versions need what

| Device runs | Exact alarms need | Default state | Notes |
|---|---|---|---|
| Android 9 to 11 (API 28 to 30) | Nothing | Always allowed | The permission does not exist |
| Android 12, 12L (API 31, 32) | `SCHEDULE_EXACT_ALARM` | Granted at install; the person can revoke it under Special app access, "Alarms & reminders" | Without it, a `SecurityException` |
| Android 13 (API 33) | `SCHEDULE_EXACT_ALARM` or `USE_EXACT_ALARM` | `SCHEDULE_EXACT_ALARM` granted at install; `USE_EXACT_ALARM` always granted | `USE_EXACT_ALARM` added in API 33 |
| Android 14 to 17 (API 34 to 37) | Same | `SCHEDULE_EXACT_ALARM` **denied** by default for newly installed apps targeting Android 13+; `USE_EXACT_ALARM` always granted | The app must send the person to settings |

- [Documented] Requirement from Android 12 and the `SecurityException`; `canScheduleExactAlarms()`; `ACTION_REQUEST_SCHEDULE_EXACT_ALARM` opens the "Alarms & reminders" screen; when the permission is revoked "your app stops, and all future exact alarms are canceled"; when it is granted the system sends `ACTION_SCHEDULE_EXACT_ALARM_PERMISSION_STATE_CHANGED` and the app should reschedule. https://developer.android.com/develop/background-work/services/alarms/schedule
- [Documented] Denied by default on Android 14+ for newly installed apps targeting Android 13+; still denied after a backup-and-restore to a new device; apps on the battery-optimisation exemption list may always set exact alarms. https://developer.android.com/about/versions/14/changes/schedule-exact-alarms
- [Documented] `USE_EXACT_ALARM` is "granted automatically" and "cannot be revoked by the user". Declare only one of the two per device, using `android:maxSdkVersion="32"` on `SCHEDULE_EXACT_ALARM` if `USE_EXACT_ALARM` is declared. https://developer.android.com/reference/android/Manifest.permission
- [Documented] New apps on Google Play must target Android 16 (API 36) or higher since 31 August 2026, so this app is always in the "targets Android 13+" case. https://developer.android.com/google/play/requirements/target-sdk
- [Documented by implication] The grant-at-install state on Android 12 and 13 follows from the Android 14 page saying the permission is "no longer being pre-granted". I found no page that states the Android 12 and 13 default directly.
- Android 15, 16 and 17: I read the behaviour-change pages for all three and found no further change to the exact-alarm permissions. Android 17 (API 37) is the newest release documented on developer.android.com on the research date. https://developer.android.com/about/versions/17/behavior-changes-all

### What Google Play policy says

[Documented] Policy page "Permissions and APIs that Access Sensitive Information", section "Exact Alarm Permission". https://support.google.com/googleplay/android-developer/answer/16558241

- "`USE_EXACT_ALARM` is a restricted permission and apps must only declare this permission if their core functionality supports the need for an exact alarm."
- Allowed only when "your app's core, user facing functionality requires precisely-timed actions, such as: The app is an alarm or timer app. The app is a calendar app that shows event notifications."
- Apps that do not meet the criteria "will be disallowed from publishing on Google Play". A Play Console declaration is required.
- "If you have a use case for exact alarm functionality that's not covered above, you should evaluate if using `SCHEDULE_EXACT_ALARM` as an alternative is an option."
- "Don't use this permission for non-critical features that do not directly contribute to the app's main purpose."

`SCHEDULE_EXACT_ALARM` has no category restriction in that policy. The Android reference limits it to "user-facing features that require exact alarms" [Documented, Manifest.permission reference]. An Alert at a deadline the person chose is a user-facing feature.

### Would this app qualify?

- **`SCHEDULE_EXACT_ALARM`: yes.** [Inference, high confidence] Alerts and Pings are user-facing, requested by the person, and the policy names this permission as the route for apps outside the alarm and calendar categories. The cost: on Android 14+ the person must turn on "Alarms & reminders" for the app, and the app must cope when they do not.
- **`USE_EXACT_ALARM`: not established.** [Inference] The app is neither a clock app nor a calendar app in the ordinary sense. It can be argued that a countdown to a dated deadline with a notification at that moment is a "timer" or a calendar-style "event notification", and that notifications are core. It can equally be argued that the core function is showing time remaining on the lock and home screens and that notifications are secondary. Google decides this at review through the Play Console declaration, and I found no published guidance or precedent for countdown apps. Declaring it risks a rejected release.
- A workable plan that does not depend on that decision [Inference]: declare `SCHEDULE_EXACT_ALARM`, ask for it at the moment the person first turns on an Alert or Ping, and when it is denied fall back to `setAndAllowWhileIdle()` and say in the app that notifications may be late. The Android 14 page recommends this graceful degradation.
- What `USE_EXACT_ALARM` would buy beyond skipping the settings trip [Documented]: exemption from the restricted bucket and a floor at the working-set bucket. An active home-screen widget gives the restricted-bucket exemption too.

### The battery-optimisation exemption is a separate permission

- [Documented] `ACTION_REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` shows a direct system prompt. "Google Play policies prohibit apps from requesting direct exemption from Power Management features ... unless the core function of the app is adversely affected." The page's table of acceptable cases lists chat and calling apps that cannot use FCM, safety apps, task automation apps and some companion-device apps. A countdown or reminder app is not in the table. https://developer.android.com/training/monitoring-device-state/doze-standby
- [Documented] "Most apps can invoke" `ACTION_IGNORE_BATTERY_OPTIMIZATION_SETTINGS`, which only opens the list for the person to change. Same page.
- [Documented] Even an exempt app's "regular AlarmManager alarms don't fire" in Doze, so the exemption does not replace while-idle alarms. Same page.
- Whether this app could justify the direct prompt under Play policy: not established. [Inference] The settings-list intent is the safe choice.

## 3. The notification runtime permission (Android 13 and later)

[Documented] https://developer.android.com/develop/ui/views/notifications/notification-permission

- Android 13 (API 33) added the runtime permission `POST_NOTIFICATIONS`. On a new install on Android 13+, "notifications are off by default" until the person grants it.
- An app targeting Android 13+ "has complete control over when the permission dialog is displayed". Guidance: ask in context, after a user action that makes the need obvious. For this app that is when the person first turns on an Alert or a Ping.
- "Allow" enables all channels. "Don't allow" blocks every notification from the app. Swiping the dialog away changes nothing.
- Check with `areNotificationsEnabled()` before relying on a notification. The person "can revoke the permission at any time".
- On Android 9 to 12 there is no runtime permission. Notifications are on by default, and the person can turn off the app or a single channel in settings.
- Hibernation resets runtime permissions, including this one [Documented, hibernation page above].

[Inference] An alarm that fires while the permission is denied does its work and shows nothing, so the app must show the permission state wherever Alerts and Pings are configured. `Settings.ACTION_APP_NOTIFICATION_SETTINGS` (API 26+) opens the app's notification settings directly [Documented]. https://developer.android.com/reference/android/provider/Settings

## 4. What must be rescheduled, and when

| Event | What happens | What the app must do | Label |
|---|---|---|---|
| Reboot | "By default, all alarms are canceled when a device shuts down" | Receive `ACTION_BOOT_COMPLETED` (permission `RECEIVE_BOOT_COMPLETED`) and set every alarm again. Only delivered if the app "has already been launched by the user at least once" | [Documented] alarms guide |
| Reboot, before first unlock | `ACTION_BOOT_COMPLETED` arrives only after the person unlocks. `ACTION_LOCKED_BOOT_COMPLETED` arrives earlier but only to components marked `directBootAware`, which can use only device-encrypted storage | Decide whether an Alert due between restart and first unlock matters. If not, post missed Alerts on `BOOT_COMPLETED` | [Documented] https://developer.android.com/privacy-and-security/direct-boot |
| App update | Current AOSP keeps alarms across an update ("This package is being updated; don't kill its alarms") and re-checks the exact-alarm permission, removing exact alarms if it was lost | Do not rely on this. Receive `ACTION_MY_PACKAGE_REPLACED` and reschedule | [Source] AOSP `UninstallReceiver`; broadcast is [Documented] https://developer.android.com/reference/android/content/Intent |
| Time-zone change | `ACTION_TIMEZONE_CHANGED` is exempt from the manifest-receiver ban: "Clock apps might need to receive these broadcasts to update alarms when the time, timezone, or alarms change" | Recompute every trigger that came from a local date and time, then reschedule | [Documented] https://developer.android.com/develop/background-work/background-tasks/broadcasts/broadcast-exceptions |
| Clock change | `android.intent.action.TIME_SET` is exempt in the same way | Reschedule anything set on an elapsed-time clock; re-check anything now in the past | [Documented] same page |
| Exact-alarm permission granted | System sends `ACTION_SCHEDULE_EXACT_ALARM_PERMISSION_STATE_CHANGED` | Upgrade inexact fallbacks to exact alarms | [Documented] alarms guide |
| Exact-alarm permission revoked | "Your app stops, and all future exact alarms are canceled" | On next start, check `canScheduleExactAlarms()` and reschedule as inexact | [Documented] alarms guide |
| Force stop | All alarms removed; nothing runs until the person opens the app. Android 15+ then delivers `ACTION_BOOT_COMPLETED` | Reschedule on every app start as well as on boot | [Documented] Android 15 changes; [Source] older versions |
| Hibernation ends | The system does not reschedule "jobs, alerts, and notifications"; `ACTION_BOOT_COMPLETED` is delivered when the app leaves hibernation | Same receiver; ask for the notification permission again | [Documented] hibernation page |
| Move to a new phone | Alarms do not transfer; `SCHEDULE_EXACT_ALARM` is denied again on Android 14+ | Reschedule on first start | [Documented] Android 14 exact-alarm page |
| Each Ping fires | Repeating alarms are inexact, so each Ping is a one-off | Set the next Ping from the receiver | [Documented] AlarmManager reference |

Notes:

- [Documented] Clock types: `RTC_WAKEUP` fires at a wall-clock time and is affected "if the user changes the device's time setting"; `ELAPSED_REALTIME_WAKEUP` counts time since boot and "isn't affected by time zone or locale". Alarms guide.
- [Inference] A Countdown's deadline is a local date and time, so its Alert must be recomputed when the zone changes. A Ping is an interval, so the elapsed clock suits it, unless Pings are meant to land on round clock times.
- [Inference] The simplest correct design is one idempotent "reschedule everything from the database" routine, called from all of the events above and from every app start. Because OEM settings can be reset by firmware updates [Community, dontkillmyapp.com/samsung], running it on every start also repairs silent losses.
- [Documented] `WorkManager` work "persists and is rescheduled across device reboots" with no code from the app. https://developer.android.com/develop/background-work/background-tasks/persistent
- `ACTION_DATE_CHANGED` and `ACTION_PACKAGE_REPLACED` are not in the list of exempt broadcasts, so a manifest receiver cannot rely on them [Documented, broadcast-exceptions page].

## 5. Samsung and Xiaomi battery management

### Samsung (One UI)

Samsung documents its layer for developers. https://developer.samsung.com/mobile/app-management.html

- [Documented] **Sleeping apps**: "Background applications that have not been used for about 3 days and causing poor system health (ex. battery consumption) will go into the sleeping mode. A bucket restriction applies to any sleeping applications, and features such as Job, Alarm, and Foreground-service are restricted." The page points to Android's restricted bucket for the meaning of the restriction. The person can also put a specific app to sleep by hand.
- [Documented] **Deep sleeping apps**: apps "not used for a long period of time (currently set to 16 days, but subject to change according to Samsung policies)". They "only become active when the user opens them" and "can't perform any activities, including notifications or updates".
- [Documented] **Exceptions**: the person can exempt an app at Settings > Device care > Battery > Background usage limits, in the "Never sleeping apps" list.
- [Documented] **Opening the screen from the app**: Samsung publishes an intent. Action `com.samsung.android.sm.ACTION_OPEN_CHECKABLE_LISTACTIVITY`, package `com.samsung.android.lool`, integer extra `activity_type` with 0 for sleeping apps, 1 for deep sleeping apps, 2 for never sleeping apps. It opens the list. The page gives no way for an app to add itself or to read which list it is in.
- [Documented] Since One UI 6.0 (Android 14), "foreground services of apps targeting Android 14 will be guaranteed to work as intended". This promise covers foreground services only. It says nothing about alarms.
- [Documented] Samsung's support page for owners describes the same three lists and a switch, "Put unused apps to sleep": "If you haven't used an app in a while, it will automatically be put to sleep." Path given there: Settings > Battery and device care > Battery > Background usage limits. https://www.samsung.com/us/support/answer/ANS00088422/
- [Community] dontkillmyapp.com reports that on Samsung an app unused for 3 days can no longer start from the background ("alarms will not work anymore"), that "Put unused apps to sleep" is the main cause, that the person should also consider turning off Adaptive battery, and that Samsung "may re-add" an app to the restricted lists after a firmware update. https://dontkillmyapp.com/samsung
- [Community] One developer reported an app that did not appear in the list of apps that can be set to never sleep; a Samsung Developer Relations reply suggested a support request and the thread shows no resolution. https://forum.developer.samsung.com/t/app-not-in-do-not-sleep-list/20672
- Not established: whether a permission-backed exact alarm or `setAlarmClock()` still fires for a "sleeping" app; whether tapping or merely receiving a Ping counts as "use" for Samsung's 3-day and 16-day clocks; the exact menu wording on the One UI version of the Android 13 test device.

[Inference] On the Samsung Android 13 test device two clocks run for an unopened app: Samsung's sleeping state from about day 3 (when Samsung judges the app to be hurting system health), and stock Android's restricted bucket from day 8. Either can cut hourly Pings to one a day. A Countdown app is exactly the kind of app a person sets up once and does not open again, so the Never-sleeping step matters even though notifications will work in the first days of testing.

### Xiaomi (MIUI, HyperOS)

- Official documentation: I found none for developers. Searches of mi.com, dev.mi.com and Xiaomi's community site returned no page that describes Autostart, the per-app battery saver, or their effect on alarms. dontkillmyapp.com states the same: "There are no APIs and no documentation for those extensions." [Community] https://dontkillmyapp.com/xiaomi
- [Documented] Xiaomi's own support FAQ for owners says only: check that notifications are enabled for the app at Settings > Notifications & Control center > App notifications, turn off Do not disturb, and "the smartphone has Battery saver mode that can limit background processes and notifications", so turn it off at Settings > Battery. It does not mention Autostart. https://www.mi.com/global/support/faq/details/KA-93202/
- [Community] "In default settings, background processing simply does not work right and apps using them will break." https://dontkillmyapp.com/xiaomi
- [Community] The settings reported to matter, from dontkillmyapp.com and several app vendors' help pages:
  - **Autostart**: Security app > Permissions > Autostart, or on MIUI 14 Settings > Apps > the app > App permissions > Background autostart. Reported effect when off: once the app's process is gone, alarms and the boot broadcast do not start it again.
  - **Per-app battery saver**: Security > Battery > App battery saver > the app > "No restrictions" on MIUI; Settings > Apps > Manage apps > the app > Battery saver > "No restrictions" on HyperOS.
  - **Lock in recents**: open recent apps and drag the app's card down, or long-press it and tap the padlock, so that clearing recents does not kill it.
  - **MIUI Optimization** (a Developer options switch on MIUI 12) is reported to break background tasks.
  - HyperOS guides repeat the same three steps. https://donate.wingsforlifeworldrun.com/wflwr-app-settings/android/xiaomi and https://safelagoon.crunch.help/en/help-center/for-xiaomi-devices
- [Community] Results are mixed: some users report late or missing notifications after doing all of this. https://xiaomi.eu/community/threads/xiaomi-14-delayed-notifications-did-everything.71692/
- [Community] One alarm-app vendor advises re-checking Autostart and battery saver after every HyperOS update. https://beyondalarm.app/blog/xiaomi-alarm-not-going-off
- [Community] Opening the Autostart screen: the open-source AutoStarter library launches component `com.miui.permcenter.autostart.AutoStartManagementActivity` in package `com.miui.securitycenter`. This is not a published interface; reports say the path has changed between MIUI and HyperOS versions. https://github.com/judemanutd/AutoStarter
- [Community] Reading whether Autostart is on: the MIUI-autostart library does it through non-public interfaces, tested by its author on MIUI 10 to 14, not on HyperOS. https://github.com/XomaDev/MIUI-autostart
- dontkillmyapp.com notes that Xiaomi's Android One phones behave much better than MIUI ones. [Community]

For the Xiaomi Android 9 test device specifically:

- [Documented] No exact-alarm permission and no notification permission exist on Android 9, so neither can be the cause of a missed notification there.
- [Source] Stock Android 9 delays a non-alarm-clock alarm by up to 2 hours when the app is in the rare bucket. Xiaomi may have changed this; unknown.
- [Inference] If an Alert or Ping does not appear on this device, the first suspects are Autostart and the per-app battery saver, then the standby bucket.

### Can the app open these settings screens directly?

| Screen | How | Label |
|---|---|---|
| Exact alarms ("Alarms & reminders") | `Settings.ACTION_REQUEST_SCHEDULE_EXACT_ALARM`, Android 12+ | [Documented] alarms guide |
| App notification settings | `Settings.ACTION_APP_NOTIFICATION_SETTINGS`, Android 8+ | [Documented] Settings reference |
| Battery-optimisation list | `Settings.ACTION_IGNORE_BATTERY_OPTIMIZATION_SETTINGS` | [Documented] Doze page |
| Direct battery-optimisation prompt | `Settings.ACTION_REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`; restricted by Play policy | [Documented] Doze page |
| Hibernation switch | `IntentCompat.createManageUnusedAppRestrictionsIntent()` | [Documented] hibernation page |
| App info page (works everywhere) | `Settings.ACTION_APPLICATION_DETAILS_SETTINGS` | [Documented] Settings reference |
| Samsung sleeping lists | Samsung's published intent, above | [Documented] Samsung developer page |
| Xiaomi Autostart list | Unpublished component name, above | [Community] |

[Inference] Every vendor-specific launch must be wrapped so that failure falls back to the app info page plus written steps, because the Xiaomi component is unpublished and the Samsung one is absent on other brands. None of these screens can be changed by the app; the person must flip the switch.

## 6. Shortest practical Ping interval, and limits on notification frequency

### Scheduling limits

- [Documented] In Doze a while-idle alarm fires at most once per 9 minutes per app (Doze page), "7 per hour" (power-details page), or at intervals "such as 15 minutes" (AlarmManager reference).
- [Documented] Bucket quotas for alarms that are not exempt: 10 per hour in the working set, 2 per hour in frequent, 1 per hour in rare, 1 per day in restricted.
- [Source] `setRepeating()` intervals under 60 seconds are raised to 60 seconds, and a trigger less than 5 seconds ahead is pushed to 5 seconds (AOSP defaults `MIN_INTERVAL`, `MIN_FUTURITY`).
- [Documented] `WorkManager` periodic work: 15 minutes minimum, and not during Doze.

What follows [Inference]:

- **Hourly Pings** fit every documented limit except the restricted bucket (one a day), and are exactly at the limit in the rare bucket (one an hour) if the alarm is not exempt. With the exact-alarm permission on Android 12+, current AOSP exempts them from bucket quotas. On Android 9 to 11 an app in the rare bucket can see hourly Pings slip, by up to 2 hours on Android 9 per the source.
- **15 minutes** is the shortest interval that every official figure allows in Doze. I suggest it as the shortest option offered.
- **Under about 10 minutes** cannot be kept while the phone is in Doze on any version, by the documented 9-minute rule. While the phone is awake or charging it would work.
- The Doze allowance is shared by the whole app. Ten Countdowns with hourly Pings at different minutes would need ten wake-ups an hour, over the documented 7. Aligning all Pings to shared ticks (for example every Ping on the quarter hour) keeps the app at four or fewer wake-ups an hour whatever the number of Countdowns.
- Alerts share the same allowance. An Alert that falls within 9 minutes of a Ping wake-up may be delayed in Doze unless both are posted from the same alarm.

### System limits on notifications themselves

- [Documented] "Android applies a rate limit when updating a notification. If you post updates to a notification too frequently—many in less than one second—the system might drop updates." https://developer.android.com/develop/ui/views/notifications/build-notification
- [Source] The limit is 5 enqueues per second per app for updates, and an app can hold at most 50 notifications at once (`DEFAULT_MAX_NOTIFICATION_ENQUEUE_RATE`, `MAX_PACKAGE_NOTIFICATIONS`). https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/services/core/java/com/android/server/notification/NotificationManagerService.java
- I found no documented cap on notifications per hour or per day. Ping frequencies are far below the limits above.
- [Documented] The softer limit is the person: "If the user repeatedly dismisses a notification, the system gives the user the option of blocking that notification in the future", and "users can see the number of daily notifications that your app sends, and they can revoke the permission at any time". https://developer.android.com/about/versions/pie/power and the notification-permission page.
- [Community] Recent Android versions have a "notification cooldown" setting that lowers the volume of alerts when one app sends many in a short time. Press reports place it in Android 15 betas and Android 16; I found no official page for it. https://www.androidauthority.com/android-16-notification-cooldown-3501276/ The AOSP notification service contains a "polite notifications" feature flag [Source].
- [Documented] Updating an existing notification with the same ID replaces it, and `setOnlyAlertOnce()` makes later updates silent. Build-notification page.
- [Inference] A Ping should update one notification per Countdown in place, on its own channel so the person can silence Pings without losing Alerts. This keeps the count far below 50 and avoids a growing stack.
- Not researched: Google Play's policies on notification spam. They were outside the ticket's list.

## What the person must do on Xiaomi and on Samsung

Steps for the person, to be shown in the app on the matching device. Menu names vary by version; the Xiaomi ones are community-reported.

### On every phone

1. Allow notifications when asked (Android 13+).
2. Allow "Alarms & reminders" when asked (Android 14+, and on Android 12 or 13 if it was turned off).
3. Do not force-stop the app. After a force stop nothing fires until the app is opened again.
4. Open the app, or tap one of its notifications, from time to time. Android limits apps left untouched for 8 days and pauses apps left untouched for a few months. Turning off "Pause app activity if unused" on the app's info page removes the second limit.

### On Samsung

1. Open Settings > Battery (or Battery and device care > Battery) > Background usage limits.
2. Open "Never sleeping apps" and add the app. The app can open this list directly.
3. Check that the app is not listed under "Sleeping apps" or "Deep sleeping apps"; remove it if it is.
4. Optional, community-reported: turn off "Put unused apps to sleep" on the same screen. This affects every app on the phone, so the Never-sleeping entry is the lighter request.
5. Optional: Settings > Apps > the app > Battery > "Unrestricted". This is the stock Android switch and also exempts the app from the restricted bucket.
6. After a system update, check the lists again (community-reported that entries can be reset).

### On Xiaomi, Redmi and POCO (all community-reported)

1. Turn on Autostart for the app: Settings > Apps > Manage apps > the app > Autostart (on some versions: Security app > Permissions > Autostart, or App permissions > Background autostart).
2. Set the app's battery saver to "No restrictions": Settings > Apps > Manage apps > the app > Battery saver.
3. Lock the app in the recent-apps screen: open recents, long-press the app's card and tap the padlock (or drag the card down).
4. Keep the phone's Battery saver mode off when notifications matter (this one is from Xiaomi's own FAQ).
5. Check that notifications are on: Settings > Notifications & Control center > App notifications > the app (from Xiaomi's own FAQ).
6. After a system update, check steps 1 and 2 again.

The app cannot confirm that any Samsung or Xiaomi switch has been set (no published interface), so it can only show the steps and offer a "send a test notification in one minute" check.

## Open questions that need a real device to settle

Xiaomi, Android 9:

1. With default settings, does an exact while-idle alarm fire and post a notification (a) with the app in recents, (b) after the app is swiped out of recents, (c) after a reboot without opening the app?
2. Does turning on Autostart change (b) and (c)? Does "No restrictions" change anything further? Does locking in recents?
3. Does `setAlarmClock()` get through where `setExactAndAllowWhileIdle()` does not?
4. Which MIUI version is on the device, and does the unpublished Autostart component open on it? What are the exact menu names?
5. How late do hourly and 15-minute Pings arrive overnight, unplugged, screen off? Which standby bucket does `adb shell am get-standby-bucket` report over several days?

Samsung, Android 13:

6. Is `SCHEDULE_EXACT_ALARM` granted at install for an app targeting API 36 (expected yes on Android 13)? Check `canScheduleExactAlarms()`.
7. After 3 or more days without opening the app, does it appear under "Sleeping apps"? Do Alerts and hourly Pings still arrive? After 8 days (restricted bucket)? After 16 days (deep sleeping)?
8. Does receiving or tapping a Ping reset Samsung's unused-app clock?
9. Does adding the app to "Never sleeping apps" restore full behaviour? Does the app appear in that picker at all? Does Samsung's published intent open the list on this One UI version?
10. Does a home-screen widget, if the app has one, keep it out of the restricted bucket and out of Samsung's sleeping list?

Both:

11. Does the restricted bucket really cut permission-backed exact alarms to one a day (documentation) or leave them alone (AOSP source)? Force it with `adb shell am set-standby-bucket <package> restricted`.
12. Measured Ping lateness in forced Doze (`adb shell dumpsys deviceidle force-idle`) at 15, 30 and 60 minutes, with several Countdowns.
13. Behaviour with each phone's battery saver mode on.
14. Does being set as the wallpaper, or having a widget on screen, count as "use" for hibernation and for the vendor clocks?
15. Does the Alert due between a restart and the first unlock need handling?

Could not be established by research, and not testable on a device:

- Whether Google Play would accept `USE_EXACT_ALARM` for this app. Only a Play Console declaration and review can answer it.
- Whether Play policy would allow the direct battery-optimisation prompt for this app.
- Any official Xiaomi description of Autostart or its battery saver. None found.
- Behaviour on HyperOS versions newer than those the community pages describe.

## Sources

Official Android and Google:

- https://developer.android.com/develop/background-work/services/alarms/schedule
- https://developer.android.com/reference/android/app/AlarmManager
- https://developer.android.com/reference/android/Manifest.permission
- https://developer.android.com/reference/android/provider/Settings
- https://developer.android.com/reference/android/content/Intent
- https://developer.android.com/training/monitoring-device-state/doze-standby
- https://developer.android.com/topic/performance/appstandby
- https://developer.android.com/topic/performance/power/power-details
- https://developer.android.com/topic/performance/app-hibernation
- https://developer.android.com/topic/performance/background-optimization
- https://developer.android.com/develop/background-work/background-tasks/persistent
- https://developer.android.com/develop/background-work/background-tasks/persistent/getting-started/define-work
- https://developer.android.com/develop/background-work/background-tasks/broadcasts/broadcast-exceptions
- https://developer.android.com/develop/ui/views/notifications/notification-permission
- https://developer.android.com/develop/ui/views/notifications/build-notification
- https://developer.android.com/privacy-and-security/direct-boot
- https://developer.android.com/about/versions/pie/power
- https://developer.android.com/about/versions/12/behavior-changes-12
- https://developer.android.com/about/versions/13/behavior-changes-all
- https://developer.android.com/about/versions/13/changes/battery
- https://developer.android.com/about/versions/14/behavior-changes-all
- https://developer.android.com/about/versions/14/changes/schedule-exact-alarms
- https://developer.android.com/about/versions/15/behavior-changes-all
- https://developer.android.com/about/versions/15/behavior-changes-15
- https://developer.android.com/about/versions/16/behavior-changes-all
- https://developer.android.com/about/versions/17/behavior-changes-all
- https://developer.android.com/about/versions/17/behavior-changes-17
- https://developer.android.com/google/play/requirements/target-sdk
- https://support.google.com/googleplay/android-developer/answer/16558241 (Play policy: Permissions and APIs that Access Sensitive Information)

AOSP source:

- https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/apex/jobscheduler/service/java/com/android/server/alarm/AlarmManagerService.java
- https://android.googlesource.com/platform/frameworks/base/+/refs/heads/pie-release/services/core/java/com/android/server/AlarmManagerService.java
- https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/services/core/java/com/android/server/notification/NotificationManagerService.java

Official vendor:

- https://developer.samsung.com/mobile/app-management.html
- https://www.samsung.com/us/support/answer/ANS00088422/
- https://www.mi.com/global/support/faq/details/KA-93202/

Community:

- https://dontkillmyapp.com/samsung
- https://dontkillmyapp.com/xiaomi
- https://forum.developer.samsung.com/t/app-not-in-do-not-sleep-list/20672
- https://github.com/judemanutd/AutoStarter
- https://github.com/XomaDev/MIUI-autostart
- https://donate.wingsforlifeworldrun.com/wflwr-app-settings/android/xiaomi
- https://safelagoon.crunch.help/en/help-center/for-xiaomi-devices
- https://xiaomi.eu/community/threads/xiaomi-14-delayed-notifications-did-everything.71692/
- https://beyondalarm.app/blog/xiaomi-alarm-not-going-off
- https://www.androidauthority.com/android-16-notification-cooldown-3501276/
