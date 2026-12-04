# Can a third-party live wallpaper show on Samsung and Xiaomi lock screens?

Research for issue #2. Researched 2026-12-04 against Android 9 (API 28) through Android 16, for stock Android / Pixel, Samsung One UI, and Xiaomi MIUI / HyperOS.

Every claim carries one of these labels:

- **[documented]**: stated in official Android, AndroidX, Google Play, Samsung or Xiaomi documentation.
- **[source]**: read from AOSP source code at a named release tag; not stated in the docs.
- **[community]**: reported by developers, users or the tech press only; no primary source found.
- **[inference]**: my reasoning from the above; not tested on a device.

Samsung and Xiaomi do not publish their lock-screen code or any developer documentation about live wallpapers. Everything specific to One UI, MIUI and HyperOS below is therefore **[community]** unless marked otherwise, and the reports conflict in places. Nothing here was tested on a device.

## Answer

**The live wallpaper cannot be the only way Pinned Countdowns reach the lock screen.** It works on stock Android, probably works on the Samsung test device, and probably does not work on the Xiaomi test device.

| Platform | Android version | Can the app's live wallpaper show on the lock screen? | Confidence |
|---|---|---|---|
| Stock Android / Pixel | 9 to 13, and the first Android 14 release | Yes, but only as one wallpaper shared by home and lock screens. A live wallpaper is always the home wallpaper; it shows on the lock screen only while no separate lock-screen image is set. | **[source]** |
| Stock Android / Pixel | 14 from the December 2023 release, 15, 16 | Yes. The lock screen can have its own live wallpaper, or share one with the home screen. | **[source]**, API **[documented]** |
| Samsung One UI | 11 to 16 (One UI 3 to 8) | Mostly yes when set for "Home and lock screens", per user reports. No official statement. Reports of it not appearing, or appearing but not ticking, on some One UI 8 devices. | **[community]**, conflicting |
| Samsung test device | 13 (One UI 5) | Probably yes, shared with the home screen. Not confirmed for this version. | **[inference]** from **[community]** |
| Xiaomi MIUI / HyperOS | all | Mostly no. Developers of two live wallpaper apps say Xiaomi blocks third-party live wallpapers on the lock screen on all or most devices; a few users report workarounds. Xiaomi's own FAQ on the question does not say yes or no. | **[community]**, one non-committal **[documented]** |
| Xiaomi test device | 9 (MIUI 10 or 11) | Probably no. Reports for MIUI 10.3 and MIUI 11 say third-party wallpaper changes reach the home screen only. | **[community]** |

Four further facts shape the design:

1. **The app cannot set its own live wallpaper.** The person must confirm it in a system screen. The app can open that screen directly for its own wallpaper with `WallpaperManager.ACTION_CHANGE_LIVE_WALLPAPER`. **[documented]** / **[source]**
2. **Before Android 14 a live wallpaper cannot be lock-screen-only.** It replaces the person's home wallpaper too, so the wallpaper needs something sensible to draw on the home screen. **[source]**
3. **The wallpaper can tell lock from home on every version**, with `KeyguardManager.isKeyguardLocked()`; on Android 14 and later it can also read which screens it is assigned to. **[documented]**
4. **No third-party wallpaper can draw on the always-on display** on stock Android; the needed permission is reserved for preinstalled apps. **[source]**

**Fallbacks, in order of reach:**

- **An ongoing notification with a system-drawn ticking countdown** works on every version from API 28 and on every vendor, needs no background work to tick, and is the only surface likely to work on the Xiaomi test device. Its format is fixed at `H:MM:SS` with no days unit. **[documented]** / **[source]**
- **A static lock-screen image set by the app** (`WallpaperManager.setBitmap(..., FLAG_LOCK)`) needs only a normal permission and works in the background on stock Android, but it overwrites the person's lock wallpaper, cannot tick, can realistically be refreshed every 15 minutes or so, and is reported to do nothing on MIUI 10 and 11. **[documented]** / **[source]** / **[community]**
- **Lock-screen widgets, Live Updates, Samsung Now Bar and Xiaomi Super Island** are too new, too restricted or not meant for multi-day Countdowns. Details under Fallbacks.

## 1. Setting a third-party live wallpaper for the lock screen

### How the person sets it (all platforms)

- An app cannot set a live wallpaper itself. `WallpaperManagerService` checks `SET_WALLPAPER_COMPONENT` before binding a wallpaper component, and that permission is `signature|privileged`. **[source]** https://android.googlesource.com/platform/frameworks/base/+/refs/tags/android-16.0.0_r1/services/core/java/com/android/server/wallpaper/WallpaperManagerService.java (`setWallpaperDescriptionInternal`), https://android.googlesource.com/platform/frameworks/base/+/refs/tags/android-16.0.0_r1/core/res/AndroidManifest.xml#7196
- `ACTION_CHANGE_LIVE_WALLPAPER` (API 16): "Directly launch live wallpaper preview, allowing the user to immediately confirm to switch to a specific live wallpaper. You must specify `EXTRA_LIVE_WALLPAPER_COMPONENT` with the ComponentName of a live wallpaper component that is to be shown." **[documented]** https://developer.android.com/reference/android/app/WallpaperManager#ACTION_CHANGE_LIVE_WALLPAPER
- `ACTION_LIVE_WALLPAPER_CHOOSER` (API 7): "Launch an activity for the user to pick the current global live wallpaper." A fallback if the first intent does not resolve. **[documented]** https://developer.android.com/reference/android/app/WallpaperManager#ACTION_LIVE_WALLPAPER_CHOOSER
- Whether both intents resolve, and to which screen, on One UI 5 and on MIUI 10/11 was not established. One developer found that on an Honor (MagicOS, Android 14) tablet the newer settings intent did not resolve and the app fell back to the old AOSP picker. **[community]** https://github.com/BenoitMarchand/Micro_Review_for_AnkiDroid/issues/105

### Stock Android / Pixel, Android 9 to 13

- A live wallpaper is always the system (home) wallpaper. It is also the lock-screen wallpaper only when no lock-screen image exists. The Android 9 service says so in a comment: "Live wallpapers always are system wallpapers. ... It's also the lock screen wallpaper when we don't have a bitmap in there". **[source]** https://android.googlesource.com/platform/frameworks/base/+/refs/tags/android-9.0.0_r1/services/core/java/com/android/server/wallpaper/WallpaperManagerService.java#1070
- The lock screen draws its own image only if a lock-specific wallpaper file exists; otherwise ("When there is no selected user, show the system wallpaper") it shows the system wallpaper window through the keyguard. **[source]** https://android.googlesource.com/platform/frameworks/base/+/refs/tags/android-9.0.0_r1/packages/SystemUI/src/com/android/systemui/statusbar/phone/LockscreenWallpaper.java (`loadBitmap`), https://android.googlesource.com/platform/frameworks/base/+/refs/tags/android-9.0.0_r1/packages/SystemUI/src/com/android/systemui/statusbar/phone/StatusBarWindowManager.java#145
- The AOSP live wallpaper preview offers two targets, "Home screen" or "Home screen and lock screen". The second simply clears the lock image "so it shows through to the live wallpaper on home". If the current wallpaper is already live and no lock image exists, it sets the new one for both without asking. Same code in Android 9 and Android 13. There is no lock-only choice. **[source]** https://android.googlesource.com/platform/packages/wallpapers/LivePicker/+/refs/tags/android-9.0.0_r1/src/com/android/wallpaper/livepicker/LiveWallpaperPreview.java#275, https://android.googlesource.com/platform/packages/wallpapers/LivePicker/+/refs/tags/android-13.0.0_r1/src/com/android/wallpaper/livepicker/LiveWallpaperPreview.java#443
- Consequence: if the person later sets a separate lock-screen image, the live wallpaper silently stops appearing on the lock screen while staying on the home screen. **[inference]** from the three source facts above.

### Stock Android / Pixel, Android 14 and later

- Android 14 (API 34) added lock-screen live wallpapers: `WallpaperManager.getWallpaperInfo(int which)`, `WallpaperService.Engine.getWallpaperFlags()` and `Engine.onWallpaperFlagsChanged(int)` are all "Added in API level 34". **[documented]** https://developer.android.com/reference/android/app/WallpaperManager#getWallpaperInfo(int), https://developer.android.com/reference/android/service/wallpaper/WallpaperService.Engine#getWallpaperFlags()
- In the first Android 14 source release the feature sits behind a system property that defaults to off: `SystemProperties.getBoolean("persist.wm.debug.lockscreen_live_wallpaper", false)`. **[source]** https://android.googlesource.com/platform/frameworks/base/+/refs/tags/android-14.0.0_r1/services/core/java/com/android/server/wallpaper/WallpaperManagerService.java#1606 (same in `android-14.0.0_r11`)
- The default is `true` from tag `android-14.0.0_r17` (build UQ1A.231205.015, security patch 2023-12-05). **[source]** https://android.googlesource.com/platform/frameworks/base/+/refs/tags/android-14.0.0_r17/services/core/java/com/android/server/wallpaper/WallpaperManagerService.java#1596, tag-to-build mapping **[documented]** https://source.android.com/docs/setup/reference/build-numbers
- From tag `android-14.0.0_r29` (build AP1A.240305.019.A1, March 2024) the switch is gone and `isLockscreenLiveWallpaperEnabled()` returns `true` unconditionally; Android 15 and 16 are the same. **[source]** https://android.googlesource.com/platform/frameworks/base/+/refs/tags/android-14.0.0_r29/core/java/android/app/WallpaperManager.java#851, removal commit https://android.googlesource.com/platform/frameworks/base/+/4de11add42ad%5E%21/
- Whether any Pixel build shipped with the property turned on before December 2023 was not established.
- Setting a live wallpaper to the lock screen alone uses `setWallpaperComponentWithFlags`, which is a system API for the picker, not for apps. The person chooses the target in the system picker. **[community]** https://www.xda-developers.com/android-14-independent-lock-screen-live-wallpaper/ (written from preview builds)
- Whether other vendors' Android 14+ builds expose the lock-only choice depends on their own picker. Honor's did not in one report. **[community]** https://github.com/BenoitMarchand/Micro_Review_for_AnkiDroid/issues/105

### Samsung One UI

No Samsung documentation or developer page about third-party live wallpapers on the lock screen was found. Samsung's support pages cover only its own video wallpapers ("You can set a video as your Lock screen wallpaper") and its Dynamic Lock screen. **[documented]** https://www.samsung.com/us/support/answer/ANS00091682, https://www.samsung.com/us/support/answer/ANS00084210/

What users and developers report:

- Android 11, One UI 3.1 (Galaxy A, January 2023): for a live wallpaper installed from Google Play, the system offered only "Home Screen or Home + Lock Screen"; lock-only was offered only for Galaxy Store wallpapers. This matches the AOSP picker behaviour above. **[community]** https://community.samsung.com/au/conversations/galaxy-a/live-wallpaper-on-lock-screen-only/r1_20609863
- Several Wallpaper Engine users on Samsung phones (Fold3 2021, unnamed model May 2023, S21 FE November 2023) report a live wallpaper on the lock screen; two Fold3 users disagree on whether home and lock can differ. The app's developer: "Some phone manufacturers do not allow any live lock-screen wallpapers at all on most of their phones ... others do not allow you to set a separate lock screen wallpaper." **[community]** https://steamcommunity.com/app/431960/discussions/10/3194737075880421886
- KLWP (a live wallpaper app) users: works on the lock screen on a Galaxy S24 Ultra and an S25 Ultra (One UI 7, Android 15); on a Fold 7 and Flip 7 (One UI 8, Android 16) a newer KLWP build never or rarely appears on the lock screen while an older build does. The developer confirmed the regression is in the app version but could not reproduce it. **[community]** https://forum.kustom.rocks/t/wallpaper-not-showing-in-lockscree/11632
- Galaxy S26 Ultra (March 2026): KLWP's layers show on the lock screen but its clock "doesn't update", with battery set to Unrestricted and Samsung's depth effect off. Unresolved. **[community]** https://forum.kustom.rocks/t/clock-doesnt-update-in-lock-screen-galaxy-s26-ultra/13164
- An undated Samsung Members post (about four years old) says a live wallpaper on the lock screen "freezes" while face recognition has not yet detected a face. No replies. **[community]** https://community.samsung.com/in-bp/conversations/Suggestions/Live-wallpaper-on-the-lock-screen-with-face-detection-on/r2_12307039
- One UI 5.1 (Galaxy S22 Ultra, February 2023): a user could not get a third-party live wallpaper to stick even on the home screen from Samsung's wallpaper settings; a forum moderator guessed it is unsupported. Unresolved, and contradicted by the reports above. **[community]** https://forums.androidcentral.com/threads/on-galaxy-s22-ultra-une-ui-5-1-i-cannot-use-3rd-party-live-wallpaper.1055495

Reading of the above **[inference]**: One UI appears to keep the AOSP rule (third-party live wallpaper on the lock screen only when shared with the home screen). It usually shows. Whether it keeps redrawing every second on the lock screen is the weak point: two independent reports describe a live wallpaper that is visible but frozen there. No report was found that is specific to Android 13 / One UI 5 on the lock screen, so the Samsung test device is unconfirmed.

### Xiaomi MIUI and HyperOS

- Xiaomi's own FAQ "How to set live wallpaper from third-party app as a lock screen wallpaper?" answers only: "We recommend selecting your preferred live wallpaper from the default wallpaper settings on your phone. If you need to set a live wallpaper through a third-party application, please ensure that the application supports live wallpaper settings and that you grant the application relevant permissions, such as background running." It does not say the lock screen will show it. Page metadata: created January 2025, modified December 2025. **[documented]** https://www.mi.com/global/support/faq/details/KA-528017/
- Wallpaper Engine's help page lists Huawei and Xiaomi as "phone manufacturers ... known to not allow live wallpapers on the lock-screen" on all or some devices. **[community]** (app developer) https://help.wallpaperengine.io/en/mobile/faq.html
- The same developer, November 2021: "Xiaomi (and its sub-brands like POCO) do not allow live wallpapers on the lock-screen". In that thread one Redmi Note 9 Pro user says it worked via Settings > Wallpaper > Live; another says only Xiaomi's own animated wallpapers work; users describe workarounds for MIUI 13 and for MIUI 14 (apply a Xiaomi live or "super" wallpaper to both screens first, then apply the third-party one), and two POCO X3 Pro phones on MIUI 14 behaved differently from each other. **[community]** https://steamcommunity.com/app/431960/discussions/10/3194737075881002969
- MIUI 11: users applying a ported live wallpaper through Google's Wallpapers app report it "works for home screen ... but it can not change lock screen wallpaper". **[community]** XDA thread https://xdaforums.com/t/mod-8-0-updated-miui-12-live-super-wallpapers-ported-to-any-android-device.4095037/page-2 (quoted from the search-result excerpt; the page itself refused automated fetching)
- Redmi 13C (HyperOS era, July 2025): a user says KLWP shows only a grey screen on the lock screen while "other live wallpaper apps work fine" there. **[community]** https://forum.kustom.rocks/t/wallpaper-not-showing-in-lockscree/11632
- MIUI lock-screen theme format: the unofficial reference says showing the desktop wallpaper on the lock screen (`showSysWallpaper`) defaults to false. This suggests MIUI's lock screen has its own wallpaper layer by design. **[community]** https://nikiink.github.io/MAML-Grammar-en.htm

Reading of the above **[inference]**: on MIUI and HyperOS the lock screen draws its own wallpaper and does not normally let the home live wallpaper show through. Assume no for planning; treat any device where it works as a bonus. How MIUI or HyperOS implement this internally was not established: a claim seen in search results about a specific HyperOS class could not be found on the page it was attributed to and is not used here.

## 2. Can the wallpaper tell it is on the lock screen?

Yes, on every version in range, though only Android 14+ has a wallpaper-specific API for it.

- `KeyguardManager.isKeyguardLocked()` (API 16): "Returns whether the lock screen (also known as Keyguard) is showing." It also returns true when the lock screen is trivially dismissible by swipe, and "'Showing' refers to a logical state of the UI, regardless of whether the screen happens to be on." No permission. **[documented]** https://developer.android.com/reference/android/app/KeyguardManager#isKeyguardLocked()
- `Intent.ACTION_USER_PRESENT`: "Sent when the user is present after device wakes up (e.g when the keyguard is gone)." `ACTION_SCREEN_ON` and `ACTION_SCREEN_OFF` are delivered only to receivers registered in code, not in the manifest. A wallpaper engine can register these while it exists. **[source]** (the published Javadoc) https://android.googlesource.com/platform/frameworks/base/+/refs/tags/android-16.0.0_r1/core/java/android/content/Intent.java
- The listener API `KeyguardManager.addKeyguardLockedStateListener` (API 33) is not usable: it requires `SUBSCRIBE_TO_KEYGUARD_LOCKED_STATE`, which is `signature|module|role`. **[documented]** https://developer.android.com/reference/android/app/KeyguardManager#addKeyguardLockedStateListener(java.util.concurrent.Executor,%20android.app.KeyguardManager.KeyguardLockedStateListener), **[source]** https://android.googlesource.com/platform/frameworks/base/+/refs/tags/android-16.0.0_r1/core/res/AndroidManifest.xml#5838
- Android 14+: `Engine.getWallpaperFlags()` "Returns the current wallpaper flags indicating which screen this Engine is rendering to" (a combination of `FLAG_SYSTEM` and `FLAG_LOCK`), and `Engine.onWallpaperFlagsChanged(int)` is "Called when the current wallpaper flags change." **[documented]** https://developer.android.com/reference/android/service/wallpaper/WallpaperService.Engine#getWallpaperFlags()
  - An engine assigned to the lock screen only reports `FLAG_LOCK` and can always draw Pinned Countdowns. An engine shared by both screens reports both flags, so it still needs the keyguard check to know which one is in front. **[inference]**
- Before Android 14 the engine is always the shared home-and-lock wallpaper, so the keyguard check is the only signal. **[source]** (section 1)
- The system also sends undocumented wallpaper commands that reach `Engine.onCommand`: `android.wallpaper.wakingup` and `android.wallpaper.goingtosleep` (Android 13 source), `android.wallpaper.keyguardgoingaway` (14), `android.wallpaper.keyguardappearing` (16). All are `@hide` constants; they are not a supported contract and vendors may not send them. **[source]** https://android.googlesource.com/platform/frameworks/base/+/refs/tags/android-16.0.0_r1/core/java/android/app/WallpaperManager.java#247
- A practical recipe **[inference]**: on `onVisibilityChanged(true)` read `isKeyguardLocked()`; draw Pinned Countdowns if true; on `ACTION_USER_PRESENT` switch to the home-screen drawing. Whether `isKeyguardLocked()` and `ACTION_USER_PRESENT` behave the same on One UI and MIUI lock screens was not established. KLWP offers a "Visible if locked" layer option that users report working on Samsung, which suggests the signal is usable there. **[community]** https://forum.kustom.rocks/t/wallpaper-not-showing-in-lockscree/11632

## 3. Redraw rate on the lock screen, and always-on display

### Redraw rate

- Stock Android places no limit on how often a visible engine redraws. The engine owns a `Surface` and draws on its own schedule; the only rule is the lifecycle one: "It is very important that a wallpaper only use CPU while it is visible." **[documented]** https://developer.android.com/reference/android/service/wallpaper/WallpaperService.Engine#onVisibilityChanged(boolean)
- No throttle specific to the lock screen exists in `WallpaperService` at Android 9, 13, 14, 15 or 16. **[source]** https://android.googlesource.com/platform/frameworks/base/+/refs/tags/android-16.0.0_r1/core/java/android/service/wallpaper/WallpaperService.java
- So one redraw per second (or per minute) while the lock screen is lit is permitted on stock Android. **[inference]**
- KLWP, the best-known informational live wallpaper, "is running only when you are looking at it and even when active it updates once every second". **[community]** (app developer docs) https://docs.kustom.rocks/docs/faq/faq_klwp
- Samsung: two reports of a live wallpaper visible on the lock screen but not updating (section 1). Whether One UI pauses or snapshots third-party engines on the lock screen was not established.

### When the engine is told it is visible

- Android 9 to 13: visible means the wallpaper window is visible and the display is not off (`mVisible && mDisplayState != Display.STATE_OFF`). **[source]** https://android.googlesource.com/platform/frameworks/base/+/refs/tags/android-13.0.0_r1/core/java/android/service/wallpaper/WallpaperService.java#1532
- Android 14: visible requires the display to be fully on (`Display.isOnState(...) && !mIsScreenTurningOn`). **[source]** https://android.googlesource.com/platform/frameworks/base/+/refs/tags/android-14.0.0_r1/core/java/android/service/wallpaper/WallpaperService.java#1614
- Android 15 and 16: "Report visibility only if display is fully on or wallpaper supports ambient mode." **[source]** https://android.googlesource.com/platform/frameworks/base/+/refs/tags/android-15.0.0_r1/core/java/android/service/wallpaper/WallpaperService.java#1680

### Always-on display

- A wallpaper may draw in ambient (always-on) mode only if its metadata sets `supportsAmbientMode`, and the system refuses to bind such a wallpaper unless its package holds `AMBIENT_WALLPAPER` ("Selected service does not have android.permission.AMBIENT_WALLPAPER"), except on watches. **[source]** https://android.googlesource.com/platform/frameworks/base/+/refs/tags/android-16.0.0_r1/services/core/java/com/android/server/wallpaper/WallpaperManagerService.java#3778
- `AMBIENT_WALLPAPER` is `signature|preinstalled`: "Allows wallpaper to be rendered in ambient mode." A Play Store app cannot hold it. **[source]** https://android.googlesource.com/platform/frameworks/base/+/refs/tags/android-16.0.0_r1/core/res/AndroidManifest.xml#8196
- `Engine.onAmbientModeChanged` is hidden in Android 9 and a system API from Android 13; it is not in the public reference. **[source]** https://android.googlesource.com/platform/frameworks/base/+/refs/tags/android-13.0.0_r1/core/java/android/service/wallpaper/WallpaperService.java#747
- In Android 9 the lock-screen window shows the wallpaper during always-on only when scrims are not hiding it, which is tied to the wallpaper supporting ambient mode. **[source]** https://android.googlesource.com/platform/frameworks/base/+/refs/tags/android-9.0.0_r1/packages/SystemUI/src/com/android/systemui/statusbar/phone/StatusBarWindowManager.java#145
- Conclusion for stock Android: the app's wallpaper goes blank or is hidden on the always-on display and resumes when the screen wakes. Pinned Countdowns cannot be shown there by the wallpaper. **[inference]** from the source facts above.
- Samsung: "Show Lock screen wallpaper" keeps the lock wallpaper on the always-on display on Galaxy S24 and S25. **[documented]** https://www.samsung.com/us/support/answer/ANS10001976/ Whether a third-party live wallpaper appears there, and whether it is a frozen frame, was not established.
- Xiaomi: not established.

## 4. Battery and background limits on the wallpaper engine

### Stock Android

- The system binds the wallpaper service with `BIND_AUTO_CREATE | BIND_SHOWING_UI | BIND_FOREGROUND_SERVICE_WHILE_AWAKE` (plus `BIND_INCLUDE_CAPABILITIES` in Android 13 and later). `BIND_FOREGROUND_SERVICE_WHILE_AWAKE` is "Like BIND_FOREGROUND_SERVICE, but only applies while the device is awake." So the wallpaper process is treated like a foreground service while the screen is on, without the app declaring a foreground service or showing a notification. **[source]** https://android.googlesource.com/platform/frameworks/base/+/refs/tags/android-9.0.0_r1/services/core/java/com/android/server/wallpaper/WallpaperManagerService.java#2299, https://android.googlesource.com/platform/frameworks/base/+/refs/tags/android-13.0.0_r1/services/core/java/com/android/server/wallpaper/WallpaperManagerService.java#3155, flag text in https://android.googlesource.com/platform/frameworks/base/+/refs/tags/android-16.0.0_r1/core/java/android/content/Context.java
- If the wallpaper process dies the system rebinds it. If it dies twice within 10 seconds (`MIN_WALLPAPER_CRASH_TIME = 10000`) the system logs "Reverting to built-in wallpaper!" and the person's choice is lost. A crash loop in the engine therefore removes the wallpaper. **[source]** https://android.googlesource.com/platform/frameworks/base/+/refs/tags/android-13.0.0_r1/services/core/java/com/android/server/wallpaper/WallpaperManagerService.java#1429
- Doze applies only when "a user leaves a device unplugged and stationary for a period of time, with the screen off", so it does not affect drawing while the lock screen is lit. It does affect any background refresh the app schedules (see Fallbacks). **[documented]** https://developer.android.com/training/monitoring-device-state/doze-standby
- "Google Play policies prohibit apps from requesting direct exemption from Power Management features — Doze and App Standby — in Android 6.0 and above unless the core function of the app is adversely affected." The app may still send the person to the battery-optimisation settings list. **[documented]** same page

### Samsung

- Samsung adds its own app-sleeping lists ("Sleeping apps", "Deep sleeping apps", "Put unused apps to sleep", which can act after as little as 3 days without the app being opened) and a more eager adaptive battery. **[community]** https://dontkillmyapp.com/samsung
- The same page quotes a 2024 Samsung statement that from One UI 6 "foreground services of apps targeting Android 14 will be guaranteed to work as intended"; the page does not confirm it from user reports. **[community]** same page
- Whether these lists stop a bound wallpaper service was not established. A Kustom forum helper says Samsung "can be very aggressive with 'optimizing' third-party wallpapers" and advises setting battery use to Unrestricted, but in that thread the setting did not fix the frozen clock. **[community]** https://forum.kustom.rocks/t/clock-doesnt-update-in-lock-screen-galaxy-s26-ultra/13164

### Xiaomi

- Xiaomi's FAQ tells people to grant a third-party wallpaper app "relevant permissions, such as background running". **[documented]** https://www.mi.com/global/support/faq/details/KA-528017/
- MIUI is in "the most troubled group on the market with respect to non-standard background process limitations"; "In default settings, background processing simply does not work right". The person has to enable Autostart, set battery saver to "No restrictions", and lock the app in recents. "There are no APIs and no documentation for those extensions." The page covers MIUI 10 to 14 and does not mention HyperOS. **[community]** https://dontkillmyapp.com/xiaomi
- Wallpaper Engine's help page: "Under normal circumstances, Android should never terminate live wallpapers for power saving purposes", but if the wallpaper disappears, "disable power optimization". **[community]** https://help.wallpaperengine.io/en/mobile/faq.html

## Fallbacks

### F1. Static lock-screen image set by the app

**API and permission**

- `WallpaperManager.setBitmap(Bitmap fullImage, Rect visibleCropHint, boolean allowBackup, int which)` (API 24) with `which = FLAG_LOCK` ("set or retrieve the lock-screen-specific wallpaper"). Returns "An integer ID assigned to the newly active wallpaper; or zero on failure." Requires `SET_WALLPAPER`. **[documented]** https://developer.android.com/reference/android/app/WallpaperManager#setBitmap(android.graphics.Bitmap,%20android.graphics.Rect,%20boolean,%20int)
- `SET_WALLPAPER` is a normal permission (granted at install, no prompt). **[source]** https://android.googlesource.com/platform/frameworks/base/+/refs/tags/android-16.0.0_r1/core/res/AndroidManifest.xml#4637
- The service returns without doing anything if wallpapers are unsupported for the user or a device policy forbids changes; check `isWallpaperSupported()` and `isSetWallpaperAllowed()` first. **[documented]** https://developer.android.com/reference/android/app/WallpaperManager#isSetWallpaperAllowed(), **[source]** https://android.googlesource.com/platform/frameworks/base/+/refs/tags/android-13.0.0_r1/services/core/java/com/android/server/wallpaper/WallpaperManagerService.java#2808
- Stock Android does not require the caller to be in the foreground and applies no rate limit. It only records whether the caller was in the foreground as an extra on the `ACTION_WALLPAPER_CHANGED` broadcast. **[source]** same file, lines 2836 and 3246
- `getWallpaperId(FLAG_LOCK)` returns "the positive numeric ID of the current wallpaper of the given kind, or a negative value if no such wallpaper is configured", which lets the app check that its call took effect in the wallpaper service. **[documented]** https://developer.android.com/reference/android/app/WallpaperManager#getWallpaperId(int)

**Costs**

- It overwrites the person's lock-screen wallpaper, and the app cannot save the old one to restore later: reading wallpaper files "Requires MANAGE_EXTERNAL_STORAGE or android.Manifest.permission.READ_WALLPAPER_INTERNAL" on current Android (up to Android 12, `READ_EXTERNAL_STORAGE`). **[documented]** https://developer.android.com/reference/android/app/WallpaperManager#getWallpaperFile(int)
- On Android 9 to 13, setting a lock image while a live wallpaper is shared with the lock screen detaches the live wallpaper from the lock screen (section 1). **[inference]**
- On Android 12 and later a wallpaper change can change the system colour theme, which recreates running activities in every app; apps cannot opt out. Whether a lock-only change triggers this was not established; one developer saw a tablet take its colours from the lock wallpaper. **[community]** https://commonsware.com/blog/2021/10/31/android-12-wallpaper-changes-recreate-activities.html (cites AOSP commit 49a4a1dfceee), https://github.com/BenoitMarchand/Micro_Review_for_AnkiDroid/issues/105
- One measured data point: on an Honor Android 14 tablet a `setBitmap(..., FLAG_LOCK)` call took about one second and the new image showed on the already-lit lock screen about a second later. **[community]** same GitHub issue

**How often it can realistically be replaced in the background**

- WorkManager: "Periodic work has a minimum interval of 15 minutes", and "execution may be delayed because WorkManager is subject to OS battery optimizations, such as doze mode". **[documented]** https://developer.android.com/reference/androidx/work/PeriodicWorkRequest
- In Doze the system "Doesn't let JobScheduler run. WorkManager uses JobScheduler internally, so WorkManager tasks don't run", and defers ordinary alarms to maintenance windows. "Neither setAndAllowWhileIdle() nor setExactAndAllowWhileIdle() can fire alarms more than once per nine minutes, per app." **[documented]** https://developer.android.com/training/monitoring-device-state/doze-standby
- Exact alarms: on Android 14+, `SCHEDULE_EXACT_ALARM` is "no longer being pre-granted to most newly installed apps targeting Android 13 and higher"; `USE_EXACT_ALARM` is for "Calendar or alarm clock apps" and Play will not accept it from apps that do not qualify. **[documented]** https://developer.android.com/about/versions/14/changes/schedule-exact-alarms
- Realistic conclusion **[inference]**: the image can be refreshed about every 15 minutes while the phone is in use, less often when it has been idle, plus whenever the app's own process happens to be running (for example on `ACTION_SCREEN_OFF` if the app's live wallpaper is active on the home screen and keeps the process bound). A static image can show "3 days" or "5 hours" honestly; it cannot show minutes or seconds honestly. Vendor background limits (section 4) reduce this further.

**Do Samsung and Xiaomi honour it?**

- Samsung: no official statement found. A 2019 Samsung Community recipe sets the lock-screen image from Tasker each time the display turns off and is reported to work. **[community]** https://eu.community.samsung.com/t5/Samsung-Lounge/Howto-Change-lockcreen-wallpaper-even-the-screen-goes-off/m-p/1245707 (from the search-result excerpt; page not read in full). Not confirmed for One UI 5.
- Samsung's Dynamic Lock screen, when the person turns it on, changes the lock wallpaper "every time your Galaxy phone wakes up". Whether it overrides an app-set image was not established. **[documented]** https://www.samsung.com/us/support/answer/ANS00084210/
- Xiaomi MIUI 10.3 (Mi 6, May 2019): "on device with MIUI calling WallpaperManager#setBitmap(wallpaper, null, false, WallpaperManager.FLAG_LOCK); does not have any effect without any exceptions. (with WallpaperManager.FLAG_SYSTEM it works fine.)" The xDrip project gave up on the wallpaper and moved its graph into the notification. **[community]** https://github.com/NightscoutFoundation/xDrip/issues/879
- Xiaomi MIUI 11, Android 10 (Pocophone, May 2020): the same call gives "no error, but the wallpaper doesn't update", while the home wallpaper call works. **[community]** https://github.com/fbsanches/cordova-plugin-wallpaper/issues/31
- A wallpaper app's issue tracker records 2021 user reports that the lock screen "could not be set on Xiaomi/Redmi" while the home screen worked; "Workaround was set from Gallery". **[community]** https://github.com/Hash-Studios/Prism/issues/545
- Xiaomi's Wallpaper Carousel, where enabled, is designed to "Change the lock screen wallpaper every time the screen is turned on." **[documented]** https://trust.mi.com/docs/miui-privacy-white-paper-global/4/9
- Newer MIUI and HyperOS: not established. No report either way was found for `FLAG_LOCK` on MIUI 12 to 14 or HyperOS.

### F2. Ongoing notification with a system-drawn countdown

The one fallback that works on every version and vendor in range.

- `Notification.Builder.setUsesChronometer(true)` (API 16): "Instead of presenting `when` as a timestamp, the notification will show an automatically updating display of the minutes and seconds since `when`." `setChronometerCountDown(true)` (API 24): "Sets the Chronometer to count down instead of counting up." The system UI ticks it; the app's process does not need to run. **[documented]** https://developer.android.com/reference/android/app/Notification.Builder#setUsesChronometer(boolean)
- Format limit: the chronometer text comes from `DateUtils.formatElapsedTime`, which produces only "MM:SS" or "H:MM:SS". There is no days unit; a Countdown 30 days out reads as roughly `720:00:00`. Past the deadline it shows a negative duration. **[source]** https://android.googlesource.com/platform/frameworks/base/+/refs/tags/android-16.0.0_r1/core/java/android/widget/Chronometer.java#292, https://android.googlesource.com/platform/frameworks/base/+/refs/tags/android-16.0.0_r1/core/java/android/text/format/DateUtils.java
- Lock-screen visibility is controlled by `setVisibility` (API 21; `VISIBILITY_PUBLIC`, `VISIBILITY_PRIVATE`, `VISIBILITY_SECRET`) and by the person's own lock-screen notification settings. **[documented]** https://developer.android.com/reference/android/app/Notification.Builder#setVisibility(int)
- `setOngoing(true)`: "Ongoing notifications cannot be dismissed by the user on locked devices". From Android 14 the person can dismiss them when the phone is unlocked; they stay non-dismissable "When the phone is locked". **[documented]** https://developer.android.com/about/versions/14/behavior-changes-all#non-dismissable-notifications
- Android 13 and later require the person to grant the notification permission at runtime. **[documented]** https://developer.android.com/develop/ui/views/notifications/notification-permission (not re-read in this pass)
- Prior art: xDrip moved its lock-screen information into the notification specifically because MIUI ignored the lock wallpaper call. **[community]** https://github.com/NightscoutFoundation/xDrip/issues/879
- How prominently One UI and MIUI/HyperOS show notification content on the lock screen (full card, icon only, hidden until unlock) depends on vendor defaults and the person's settings; not established here. The companion note `docs/research/notification-reliability.md` covers notifications in depth.

### F3. Live Updates (Android 16)

- Promoted ongoing notifications that "appear more prominently on system surfaces, including at the top of the notification drawer and the lock screen, and as a chip in the status bar". Requirements include a standard, `BigTextStyle`, `CallStyle`, `ProgressStyle` or `MetricStyle` notification, the manifest permission `POST_PROMOTED_NOTIFICATIONS`, a promotion request, `setOngoing(true)`, a title, and no custom `RemoteViews`. API level 36. The status-bar chip can show a countdown from the chronometer. **[documented]** https://developer.android.com/develop/ui/views/notifications/live-update
- The usage rules exclude this app's normal case: "Inappropriate uses: Ads, promotions, chat messages, alerts, upcoming calendar events, and quick access to app features", and "Don't show ambient information, such as that about the user's environment, interests, or upcoming events, in a Live Update." A Live Update "must represent an activity that is actively in progress, with a distinct start and end", although "events that are about to start can use a Live Update". **[documented]** same page
- "Original Equipment Manufacturers (OEMs) can enforce additional criteria for Live update eligibility." **[documented]** same page
- Reading **[inference]**: a Pinned Countdown days away does not qualify. The last stretch before a deadline (for example the final hour) might, as an imminent event the person asked to track. That is a product and policy judgement, not a technical one.

### F4. Samsung Now Bar and Xiaomi Super Island

- Samsung, One UI 7 (Android 15): Now Bar "Live notifications" were limited to Samsung, Google and a few partner apps. One UI 8 (Android 16) shows Android 16 Live Updates in the Now Bar. **[community]** (press) https://www.sammobile.com/news/one-ui-8-now-bar-integrates-android-16-live-updates/, https://www.androidauthority.com/one-ui-8-live-updates-support-3573794 (both from search-result excerpts)
- Samsung's One UI 8 announcement (15 September 2025) says only that the Now Bar "is also now integrated with even more third-party apps". **[documented]** https://news.samsung.com/uk/samsung-begins-official-rollout-of-one-ui-8-to-galaxy-devices
- No Samsung developer documentation for Now Bar was found. On One UI 8 the route in is the Android Live Updates API, with the eligibility limits in F3. **[inference]**
- Xiaomi: HyperOS 2 "Focus Notification" and HyperOS 3 "Super Island" show on the lock screen and always-on display. An app must apply to Xiaomi for permission (enable the service in the Mi Push portal and "Apply for permission to send Focus Notifications by email"), and the feature is "not suitable for marketing, advertising, long-running persistent information". **[community]** (Alibaba Cloud's integration guide describing Xiaomi's process; Xiaomi's own developer guide was not located) https://help.aliyun.com/en/document_detail/3037956.html
- Neither exists on the two test devices (Android 9 and Android 13).

### F5. Lock-screen widgets

- The `keyguard` widget category has existed since API 17 (`WIDGET_CATEGORY_KEYGUARD`). **[documented]** https://developer.android.com/reference/android/appwidget/AppWidgetProviderInfo#WIDGET_CATEGORY_KEYGUARD
- "Lock screen widgets will be available in AOSP for tablets and mobile starting with the release after Android 16 (QPR1)"; they were already on Pixel Tablet. "All widgets are compatible with the lock screen widget experience" unless they opt out with `not_keyguard` (API 36). "The mechanism that triggers the lock screen widget experience is customizable by the OEM." **[documented]** (Android Developers Blog, 6 March 2025) https://android-developers.googleblog.com/2025/03/widgets-on-lock-screen-faq.html
- Samsung: One UI 7 and later let the person add "one or two widgets" to the lock screen and always-on display; the support page does not say third-party widgets are included, and press coverage says they are Samsung's own apps only, with Samsung's Good Lock "LockStar" module as the way to add any widget. **[documented]** https://www.samsung.com/ae/support/mobile-devices/how-to-add-widgets-on-the-lock-screen-and-aod-in-one-ui-7-or-later/, **[community]** https://9to5google.com/2023/08/07/samsung-good-lock-lockscreen-widgets/ (from the search-result excerpt)
- Xiaomi: MIUI 10.3 "has not supported widgets on lockscreen" per one developer. **[community]** https://github.com/NightscoutFoundation/xDrip/issues/879 Current HyperOS: not established.
- Widget update limits ("will not be delivered more than once every 30 minutes" for `updatePeriodMillis`) apply on the lock screen as on the home screen. **[documented]** https://developer.android.com/reference/android/appwidget/AppWidgetProviderInfo#updatePeriodMillis See `docs/research/home-screen-widgets.md`.
- Net: a home-screen widget built for the app becomes a lock-screen widget for free on Android 16 QPR1+ devices whose vendor enables the feature. It reaches neither test device. **[inference]**

### Google Play policy notes

- "Unless the exclusive purpose of the app is that of a lockscreen, apps may not introduce ads or features that monetize the locked display of a device." Relevant if the app ever shows ads or paid upsell on a lock-screen surface. **[documented]** https://support.google.com/googleplay/android-developer/answer/9857753
- No Play policy restricting live wallpapers or programmatic wallpaper changes was found; only the pages cited in this note were checked.

## Open questions that need a real device to settle

On the Samsung test device (Android 13, One UI 5):

1. Does `ACTION_CHANGE_LIVE_WALLPAPER` open a preview for the app's wallpaper, and does it offer "Home and lock screens"?
2. With that choice, does the wallpaper appear on the lock screen, and does a once-per-second redraw visibly tick there, including while face or fingerprint unlock is waiting?
3. Do `isKeyguardLocked()` and `ACTION_USER_PRESENT` let the engine switch cleanly between lock and home drawing?
4. What does the engine see on the always-on display (visibility callback, frozen frame, nothing)?
5. Does `setBitmap(..., FLAG_LOCK)` from a background worker change the lock screen, and does it survive Dynamic Lock screen being on?
6. After several days without opening the app, is the wallpaper still running, or has app sleeping stopped it?

On the Xiaomi test device (Android 9, MIUI 10 or 11):

7. Does the app's live wallpaper appear on the lock screen at all, by any path (system picker, Themes app, the "apply a Xiaomi live wallpaper first" workaround)?
8. Does `setBitmap(..., FLAG_LOCK)` change the lock screen, and does `getWallpaperId(FLAG_LOCK)` change even when the screen does not?
9. Is the wallpaper process killed with default battery settings, and which of Autostart, "No restrictions" and locking in recents are needed to keep it?
10. How does the ongoing chronometer notification look on the MIUI lock screen with default settings?

On any Android 14+ device (emulator is enough for the first two):

11. With the wallpaper set to the lock screen only, does `getWallpaperFlags()` return `FLAG_LOCK`, and with both, does the keyguard check distinguish the two?
12. Does a lock-only `setBitmap` trigger the Android 12+ theme recolour and activity recreation?
13. On a current Samsung (One UI 7 or 8) and a current Xiaomi (HyperOS 2 or 3): does a third-party live wallpaper show and tick on the lock screen? The community reports conflict for Samsung and are thin for HyperOS.

Not answerable from public sources at all:

- How One UI and MIUI/HyperOS implement the lock-screen wallpaper internally, and whether either deliberately pauses third-party engines there.
- Whether any Pixel build enabled lock-screen live wallpapers before the December 2023 Android 14 release.
