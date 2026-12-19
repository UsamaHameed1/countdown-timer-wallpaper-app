# Design system and UI kit in Jetpack Compose, shared with Glance, the wallpaper and notifications

Research for issue #18. Researched 2026-12-19 against Compose BOM 2026.12.00 (Compose Material 3 1.5.0), Glance 1.2.0, and Android 9 (API 28) through the current platform.

Every claim carries one of these labels:

- **[documented]**: stated in official Android, AndroidX, Material Design or Figma documentation.
- **[source]**: read from AndroidX, Material Components, Material Color Utilities or Now in Android source code; not stated in the docs.
- **[community]**: reported by developers only; no primary source found.
- **[inference]**: my reasoning from the above; not tested on a device.

Analogies to web, Flutter and Expo are marked *Analogy* and are only there to orient; they are not exact.

## Answer

**Extend Material 3. Do not build a fully custom design system.** The Android docs call Material "our recommended design system" and describe three options: extend `MaterialTheme`, replace one of its subsystems, or replace it entirely. Extending keeps every Material component working with sensible defaults. For one person that is the cheapest path to accessible, consistent screens. The **Time's up** colour fits the documented "extended colours" pattern: a small `@Immutable` data class provided through a `CompositionLocal`, read through a theme object next to `MaterialTheme`.

**Use a fixed brand palette everywhere, and treat dynamic colour as an optional extra on Android 12+.** Dynamic colour does not exist on the Xiaomi test device (Android 9) or on anything below API 31, so a static scheme is needed anyway. The docs "strongly recommend" one as a fallback. The lock screen wallpaper and the notifications cannot follow the in-app dynamic scheme in a straightforward way, while a fixed palette looks the same on every surface. If dynamic colour is offered later, harmonise the **Time's up** colour towards the dynamic primary so it still reads as the same warning colour.

**Keep the raw tokens in plain Kotlin, outside Compose, and build each surface's theme from them.** Glance's theme carries colour only, and its colour set is a sealed class with a fixed list of roles. The wallpaper draws with `Paint` on a `Canvas`. Notifications take one accent colour. None of these can read a Compose `CompositionLocal`. One `object` holding ARGB values, sizes and font resource IDs can feed `MaterialTheme`, `GlanceTheme`, `Paint` and `NotificationCompat.Builder.setColor` alike.

**Organise it like Now in Android, scaled down.** Put theme files and wrapped components in one `:core:designsystem` module (or a single package to start with), give every component light and dark previews, and use those previews as the catalogue. A separate catalogue app is optional. The same previews can become screenshot tests later; the standalone Compose Preview Screenshot Testing plugin is no longer maintained, so check the AGP test-suites route first (section 3).

**For the numerals:** use the M3 display styles in `sp`, add `fontFeatureSettings = "tnum"` (tabular figures) so a ticking clock does not shift sideways, and test at 200% font scale on Android 14+. Glance has no font-feature or custom-font support, so the widget relies on a system monospace family or a `RemoteViews` layout.

**For Figma:** Figma variables with Light and Dark modes map well onto the token object. Material Theme Builder can export a Compose `Color.kt` and `Theme.kt`. Relay, Google's Figma-to-Compose tool, is gone: its documentation pages now redirect away. Figma Code Connect still lists Compose, but only as a "legacy" parser that no longer receives updates. Hand-written code from a token export is the realistic path.

## 1. How Compose theming works

*Analogy:* `MaterialTheme(...) { content }` is close to Flutter's `MaterialApp(theme: ThemeData(...))`, and `MaterialTheme.colorScheme.primary` is close to `Theme.of(context).colorScheme.primary`. On the web it is like a React context provider wrapped around the app, holding CSS custom properties.

### The three subsystems

- An M3 theme has three subsystems: colour scheme, typography and shapes. "When you customize these values, your changes are automatically reflected in the M3 components you use." **[documented]** https://developer.android.com/develop/ui/compose/designsystems/material3
- `MaterialTheme(colorScheme = …, typography = …, shapes = …) { content }`. Values are read with `MaterialTheme.colorScheme`, `MaterialTheme.typography` and `MaterialTheme.shapes`. **[documented]** same page
- Under the hood these are `CompositionLocal`s (`LocalColorScheme`, `LocalTypography`, `LocalShapes`). **[documented]** https://developer.android.com/develop/ui/compose/compositionlocal

### Colour

- A scheme is built from five key colours, each expanded to a tonal palette. You can write a `ColorScheme` by hand with `lightColorScheme(...)` and `darkColorScheme(...)`, but it is "often easier" to generate one from brand colours with Material Theme Builder, which exports `Color.kt` and `Theme.kt`. **[documented]** https://developer.android.com/develop/ui/compose/designsystems/material3
- Colour roles name a use, not a hue ("on-primary rather than on-blue"). Container and on-container pairs "have tonal values that provide accessible contrast". **[documented]** https://developer.android.com/design/ui/mobile/guides/styles/color
- *Analogy:* colour roles are semantic CSS tokens (`--color-on-surface`) rather than palette tokens (`--blue-500`).
- Use matching pairs: on-primary on primary, on-primary-container on primary-container, and so on. The docs show a tertiary-container/primary-container button as the bad example. **[documented]** https://developer.android.com/develop/ui/compose/designsystems/material3

### Typography

- The M3 type scale has 15 styles: display, headline, title, body and label, each in large, medium and small. Defaults run from `displayLarge` 57/64 down to `labelSmall` 11/16. **[documented]** https://developer.android.com/develop/ui/compose/designsystems/material3
- You do not need all 15. The docs show a product using a reduced set of five. **[documented]** same page
- M3 `Typography` has no `defaultFontFamily` parameter. Set `fontFamily` on each `TextStyle` instead. **[documented]** same page

### Shapes

- Five shape sizes: extra small, small, medium, large, extra large. Override them with `Shapes(extraSmall = RoundedCornerShape(4.dp), …)`. **[documented]** same page

### Elevation

- M3 shows elevation mainly as tonal colour overlays, and also supports shadows. `Surface` takes `tonalElevation` and `shadowElevation`. **[documented]** same page

### Dynamic colour and dark theme

- "Dynamic color is available on Android 12 and above. If dynamic color is available, you can set up a dynamic `ColorScheme`. If not, you should fall back to using a custom light or dark `ColorScheme`." **[documented]** same page
- `dynamicLightColorScheme(context)` and `dynamicDarkColorScheme(context)` are `@RequiresApi(Build.VERSION_CODES.S)` (API 31). From API 34 they read the system's own colour-role resources (`android.R.color.system_primary_light` and so on) instead of building roles from tonal palettes. **[source]** https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/compose/material3/material3/src/androidMain/kotlin/androidx/compose/material3/DynamicTonalPalette.android.kt
- Choose light or dark with `isSystemInDarkTheme()`. **[documented]** https://developer.android.com/develop/ui/compose/designsystems/material3

### Current versions

- Compose BOM **2026.12.00** is the newest listed and maps to `material3` **1.5.0**. **[documented]** https://developer.android.com/develop/ui/compose/bom/bom-mapping
- `material3` 1.5.0 is the latest stable (November 18, 2026). 1.6.0-alpha03 (December 16, 2026) is the latest alpha. **[documented]** https://developer.android.com/jetpack/androidx/releases/compose-material3
- The M3 page now also mentions "Material 3 Expressive", an expansion of M3. I did not investigate which Expressive APIs are stable in 1.5.0. **[documented]** for the mention; scope not established.

## 2. Extending Material versus a fully custom design system, and how tokens are defined

### The official options

- "While Material is our recommended design system and Jetpack Compose ships an implementation of Material, you are not forced to use it." The options are to extend `MaterialTheme`, replace one or more of its systems, or implement a fully custom design system. **[documented]** https://developer.android.com/develop/ui/compose/designsystems/custom
- **Extension properties** (for example `val ColorScheme.snackbarAction`) are "only recommended for straightforward theming value additions, or for values that are the same in different themes. If you have multiple themes, it's better to define a class with new properties instead." **[documented]** same page
- **Wrapping `MaterialTheme`**: an `@Immutable data class ExtendedColors`, a `staticCompositionLocalOf { … Color.Unspecified … }`, an `ExtendedTheme` composable that wraps `MaterialTheme` in a `CompositionLocalProvider`, and an `object ExtendedTheme { val colors @Composable get() = LocalExtendedColors.current }`. This keeps Material values and component defaults working. **[documented]** same page
- To use extended values in components, wrap the Material component in your own composable that sets those values (their example is an `ExtendedButton`), then use that composable everywhere instead of `Button`. **[documented]** same page
- A **fully custom** system has to replace things `MaterialTheme` provides besides colour, type and shape: text selection colours and the ripple (`LocalIndication`). Using Material components without a `MaterialTheme` "will result in unwanted Material color, type, and shape values and indication behavior". **[documented]** same page
- Theme system classes "should be annotated with `Stable` or `@Immutable`". The pattern is: system classes, then a `CompositionLocal` per system with "reasonable defaults like `Color.Unspecified`", then a theme function, then a theme object. **[documented]** https://developer.android.com/develop/ui/compose/designsystems/anatomy

### CompositionLocal

*Analogy:* `CompositionLocal` is React context. `CompositionLocalProvider` is the `<Provider>`, and `.current` is `useContext`. Flutter's equivalent is an `InheritedWidget`.

- `compositionLocalOf`: a change recomposes only the readers. `staticCompositionLocalOf`: reads are not tracked, so a change recomposes the whole provided subtree. "If the value provided to the `CompositionLocal` is highly unlikely to change or will never change, use `staticCompositionLocalOf`." **[documented]** https://developer.android.com/develop/ui/compose/compositionlocal
- A `CompositionLocal` "should have a good default value", and should only be used for concepts that are tree-scoped. The docs warn against overuse; a screen's `ViewModel` is their example of a bad fit. **[documented]** same page
- Theme colours change only when light/dark or dynamic colour changes, and that re-creates the theme anyway. So `staticCompositionLocalOf` fits extended colours, which is also what the custom design system page uses. **[inference]**

### Tokens beyond colour, type and shape

- Nothing in Material's Compose theme covers spacing or motion. The custom page models a new system (its example is `CustomElevation`) the same way as colours: a class, a `CompositionLocal` and a theme-object getter. **[documented]** https://developer.android.com/develop/ui/compose/designsystems/custom
- Spacing is a set of fixed `Dp` values that never change by theme. A plain `object Spacing { val m = 16.dp }` is enough; there is no need for a `CompositionLocal`. **[inference]** from the "good default / tree-scoped" criteria above
- Now in Android follows the same approach for its non-Material tokens: `BackgroundTheme`, `GradientColors` and `TintTheme`, each an `@Immutable` data class with a `staticCompositionLocalOf`, provided in `NiaTheme` around `MaterialTheme`. **[source]** https://github.com/android/nowinandroid/blob/main/core/designsystem/src/main/kotlin/com/google/samples/apps/nowinandroid/core/designsystem/theme/Theme.kt and `Background.kt` in the same folder

### Sketch: a Time's up colour as an extended colour

**[inference]**, following the documented extended-theme pattern. Names are placeholders.

```kotlin
@Immutable
data class CountdownColors(
    val timesUp: Color,            // a Countdown in Time's up
    val onTimesUp: Color,
    val timesUpContainer: Color,
    val onTimesUpContainer: Color,
)

val LocalCountdownColors = staticCompositionLocalOf {
    CountdownColors(Color.Unspecified, Color.Unspecified, Color.Unspecified, Color.Unspecified)
}

@Composable
fun CountdownTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    content: @Composable () -> Unit,
) {
    val t = if (darkTheme) Tokens.dark else Tokens.light   // plain Kotlin, section 5
    val scheme = if (darkTheme) DarkScheme else LightScheme // built from Tokens
    CompositionLocalProvider(
        LocalCountdownColors provides CountdownColors(
            timesUp = Color(t.timesUp), onTimesUp = Color(t.onTimesUp),
            timesUpContainer = Color(t.timesUpContainer), onTimesUpContainer = Color(t.onTimesUpContainer),
        ),
    ) {
        MaterialTheme(colorScheme = scheme, typography = CountdownTypography, content = content)
    }
}

object CountdownTheme {
    val colors: CountdownColors
        @Composable @ReadOnlyComposable get() = LocalCountdownColors.current
}
```

The four roles mirror Material's container/on-container pairing, so **Time's up** gets the same contrast guarantees as `error` and `errorContainer` if its tones are chosen the same way. **[inference]** from https://developer.android.com/design/ui/mobile/guides/styles/color

## 3. Organising a component library, and previews as the catalogue

### Now in Android's `:core:designsystem`

*Analogy:* a Gradle module is close to a package in a JavaScript monorepo, and `:core:designsystem` plays the role of a React component library package that the feature modules import.

- Folder layout: `theme/` (`Color.kt`, `Type.kt`, `Theme.kt`, `Background.kt`, `Gradient.kt`, `Tint.kt`), `component/` (`Button.kt`, `Chip.kt`, `IconButton.kt`, `Navigation.kt`, `Tabs.kt`, `Tag.kt`, `TopAppBar.kt`, `LoadingWheel.kt`, `ViewToggle.kt`, `Background.kt`, `DynamicAsyncImage.kt`, `scrollbar/`) and `icon/NiaIcons.kt`. **[source]** https://github.com/android/nowinandroid/tree/main/core/designsystem/src/main/kotlin/com/google/samples/apps/nowinandroid/core/designsystem
- The module exposes Compose Foundation, Material 3, Material 3 adaptive and the extended icons as `api` dependencies, so feature modules get them through the design system. **[source]** https://github.com/android/nowinandroid/blob/main/core/designsystem/build.gradle.kts
- Components are thin wrappers named `NiaButton`, `NiaOutlinedButton`, `NiaTextButton` and so on, with a `NiaButtonDefaults` object. **[source]** `component/Button.kt`, same repo
- `NiaTheme(darkTheme = isSystemInDarkTheme(), androidTheme = false, disableDynamicTheming = true)` picks a scheme. Dynamic colour is **off by default**, and `supportsDynamicTheming()` checks `SDK_INT >= S`. **[source]** `theme/Theme.kt`
- A custom lint check (`DesignSystemDetector`) flags direct use of `MaterialTheme`, `Button`, `TopAppBar` and others, and names the `Nia*` replacement. **[source]** https://github.com/android/nowinandroid/blob/main/lint/src/main/kotlin/com/google/samples/apps/nowinandroid/lint/designsystem/DesignSystemDetector.kt
- Previews: a `@ThemePreviews` annotation (two `@Preview`s with `UI_MODE_NIGHT_NO` and `UI_MODE_NIGHT_YES`) is defined in `component/Background.kt`, and `@DevicePreviews` (phone, landscape, foldable, tablet, desktop) in `:core:ui`. **[source]** same repo
- Screenshot tests for the module use Roborazzi (`alias(libs.plugins.roborazzi)`, `BackgroundScreenshotTests.kt`), which is a third-party library, not Google's tool. **[source]**
- `app-nia-catalog` is a separate small app whose `Catalog.kt` lays out every `Nia*` component in a `LazyColumn` under `NiaTheme`. **[source]** https://github.com/android/nowinandroid/blob/main/app-nia-catalog/src/main/kotlin/com/google/samples/apps/niacatalog/ui/Catalog.kt

### Previews

*Analogy:* `@Preview` functions are Storybook stories that render inside the IDE. A multipreview annotation is a story with several args presets. The NiA catalogue app is a Storybook deployed to a phone.

- `@Preview` renders a composable in Android Studio without an emulator, through `Layoutlib`. There is no network or file access, and some `Context` APIs are missing. **[documented]** https://developer.android.com/develop/ui/compose/tooling/previews
- Parameters include `uiMode`, `fontScale`, `locale`, `device`, `widthDp`/`heightDp`, `showSystemUi`, `apiLevel`, and `wallpaper` for previewing dynamic colour (Compose 1.4.0+). **[documented]** same page
- Built-in multipreview templates, from `ui-tooling-preview` 1.6.0-alpha01: `@PreviewScreenSizes`, `@PreviewFontScales`, `@PreviewLightDark`, `@PreviewDynamicColors`. **[documented]** same page. The issue says `@PreviewFontScale`; the documented name is `@PreviewFontScales`.
- Custom multipreview: an `annotation class` carrying several `@Preview`s. `@PreviewParameter` with a `PreviewParameterProvider` renders one preview per sample value. **[documented]** same page
- Previews should take state as parameters and not construct a `ViewModel`. **[documented]** same page

### Compose Preview Screenshot Testing

- Google's tool turns previews marked `@PreviewTest` in a `screenshotTest` source set into host-side screenshot tests, with `updateDebugScreenshotTest` and `validateDebugScreenshotTest` tasks and an HTML diff report. **[documented]** https://developer.android.com/studio/preview/compose-screenshot-testing
- That page now opens with a caution: the standalone `com.android.compose.screenshot` plugin "is no longer maintained", and Google recommends AGP test suites with AGP 9.5 or higher instead. **[documented]** same page; the replacement is at https://developer.android.com/studio/preview/compose-screenshot-testing-with-testsuites (I did not read it).
- Roborazzi, Paparazzi and Showkase are community tools; NiA uses Roborazzi. I did not research them here. **[community]**

## 4. How much of the theme Glance widgets can share

### Colour: yes, through `ColorProviders`

- "Glance provides an API to manage the color theme. For other style attributes, such as `TextStyle`, declare top-level variables." **[documented]** https://developer.android.com/develop/ui/compose/glance/theme
- `GlanceTheme` "only provides color", unlike a Compose theme. **[source]** https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/glance/glance/src/main/java/androidx/glance/GlanceTheme.kt
- With no colours passed, `GlanceTheme` uses the platform's dynamic colours on devices that support them and "falls back to the Material baseline theme" elsewhere. **[documented]** https://developer.android.com/develop/ui/compose/glance/theme. The default `DynamicThemeColorProviders` reads `R.color.glance_*` resources, which the library defines in `values`, `values-night`, `values-v31` and `values-night-v31`. **[source]** https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/glance/glance/src/main/java/androidx/glance/color/ColorProviders.kt and the library's `res/` folder
- To use the app's own scheme, pass `ColorProviders(light = LightColors, dark = DarkColors)` from `androidx.glance.material3`. The docs also show passing your scheme only below API 31 and the dynamic default above. **[documented]** https://developer.android.com/develop/ui/compose/glance/theme
- `ColorProviders(light, dark)` turns each Compose `ColorScheme` role into `ColorProvider(day = …, night = …)`. It derives the Glance-only `widgetBackground` role from `secondaryContainer` with a tone adjustment. **[source]** https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/glance/glance-material3/src/main/java/androidx/glance/material3/Material3Themes.kt
- **`ColorProviders` is a `sealed class` with a fixed list of 27 roles** (primary through inversePrimary, plus `widgetBackground`). An app cannot add a **Time's up** role to it. **[source]** `ColorProviders.kt` above
- A custom colour still works as a standalone value: the public `ColorProvider(day: Color, night: Color)` returns a provider that picks by the context's night mode. **[source]** https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/glance/glance/src/main/java/androidx/glance/color/DayNightColorProviders.kt. So the widget's **Time's up** colour can be `ColorProvider(day = Color(Tokens.light.timesUp), night = Color(Tokens.dark.timesUp))`, kept in a top-level `object`. **[inference]**
- Glance's `ColorProviders` covers fewer roles than `material3` 1.5.0's `ColorScheme`. For example, it has none of the `surfaceContainer*` roles. **[source]** compare the role list above with the `ColorScheme` fields in `DynamicTonalPalette.android.kt`, section 1

### Typography: partly

- `TextStyle` has `color`, `fontSize`, `fontWeight`, `fontStyle`, `textAlign`, `textDecoration` and `fontFamily`. There is **no `fontFeatureSettings`, letter spacing or line height**. **[source]** https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/glance/glance/src/main/java/androidx/glance/text/TextStyle.kt
- "`fontFamily` supports all system fonts … but custom fonts in apps aren't supported." `FontFamily` offers `Serif`, `SansSerif`, `Monospace` and `Cursive`, or a family name string. **[documented]** https://developer.android.com/develop/ui/compose/glance/build-ui and **[source]** `glance/text/FontFamily.kt`
- So the widget cannot use the app's brand font or tabular figures through Glance. It can use `FontFamily.Monospace`, whose digits are fixed-width by design. **[inference]**
- A `RemoteViews` XML layout embedded with `AndroidRemoteViews` (the ticking `Chronometer` route from the widgets research) could set `android:fontFeatureSettings` or `android:fontFamily` on its `TextView`. Whether a custom font resource survives being inflated in the launcher process is not established. **[inference]**, needs a device test

### Shapes: limited

- `GlanceModifier.cornerRadius(...)` says "Only works on Android S+". **[source]** https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/glance/glance-appwidget/src/main/java/androidx/glance/appwidget/CornerRadius.kt
- For shapes on older versions, the docs use a drawable resource: an XML `<shape>` with `<corners>`, applied with `GlanceModifier.background(imageProvider = ImageProvider(R.drawable.…))`. Resource qualifiers such as `values-night` work as usual. **[documented]** https://developer.android.com/develop/ui/compose/glance/theme
- On Android 9 a rounded widget therefore needs a drawable background, and the corner radius in that XML has to be kept in step with the token by hand. **[inference]**

### What Glance cannot do

- It cannot reuse app composables: Glance is "not directly interoperable with other existing Jetpack Compose UI elements". **[documented]** https://developer.android.com/develop/ui/compose/glance. So the UI kit's components cannot appear in widgets; only the tokens are shared. **[inference]**
- It cannot use custom fonts, font features, arbitrary shapes before Android 12, or a custom colour role inside `GlanceTheme` (all above).
- Glance previews exist (`@Preview` with width and height since 1.1.0-rc01; `providePreview` for generated picker previews since 1.2.0-alpha01). **[documented]** https://developer.android.com/jetpack/androidx/releases/glance
- Versions: Glance **1.2.0** is stable (August 26, 2026) and 1.3.0-alpha02 is the latest alpha. `glance-material3` ships in the same release train. **[documented]** same page

### Widgets built with plain RemoteViews, for comparison

- Dynamic colours in classic widgets come from `Theme.Material3.DynamicColors.DayNight` or `Theme.DeviceDefault.DayNight` on the root layout. For API 30 and below, the docs show a `values/` style overriding colours and a `values-v31/` style that overrides nothing. **[documented]** https://developer.android.com/develop/ui/views/appwidgets/enhance

## 5. Sharing tokens with the Canvas wallpaper and notifications

### One token object, three consumers

*Analogy:* this is a design-tokens JSON (Style Dictionary or similar) compiled into a plain constants module, which the React components, the email templates and the native app all import. Compose is just one consumer.

- `Paint` takes colours as ARGB `Int` (`setColor(int)`, API 1) and text size in pixels (`setTextSize`). `setTypeface` is API 1 and `setFontFeatureSettings(String)` is API 21, using the CSS `font-feature-settings` format. **[documented]** https://developer.android.com/reference/android/graphics/Paint
- Compose's `TextStyle.fontFeatureSettings` takes the same CSS format. **[source]** https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/compose/ui/ui-text/src/commonMain/kotlin/androidx/compose/ui/text/TextStyle.kt
- To convert `sp` to pixels with Android 14's nonlinear curve applied, use `TypedValue.applyDimension()`. Do not multiply by `scaledDensity` or `fontScale` yourself. **[documented]** https://developer.android.com/about/versions/14/features#non-linear-font-scaling

### Sketch: the shared token object

**[inference]**. Values are placeholders; the real ones would come from Figma or Material Theme Builder.

```kotlin
// Plain Kotlin: no Compose, Glance or Android View imports, so every surface can use it.
object Tokens {
    class Palette(
        val primary: Int, val onPrimary: Int,
        val surface: Int, val onSurface: Int,
        val timesUp: Int, val onTimesUp: Int,
        val timesUpContainer: Int, val onTimesUpContainer: Int,
    )
    val light = Palette(0xFF3A5BA0.toInt(), 0xFFFFFFFF.toInt(), /* … */ 0xFFB3261E.toInt(), /* … */)
    val dark  = Palette(0xFFB0C6FF.toInt(), 0xFF0E2F6B.toInt(), /* … */ 0xFFF2B8B5.toInt(), /* … */)

    const val countdownNumeralSp = 57f   // matches displayLarge
    const val tabularFigures = "tnum"
    // font resource ID (R.font.…) lives next to this object in the same module
}

// Compose: MaterialTheme and CountdownTheme (section 2) wrap these Ints in Color(...).
// Glance:  ColorProvider(day = Color(Tokens.light.timesUp), night = Color(Tokens.dark.timesUp))
// Canvas:  paint.color = palette.timesUp
//          paint.typeface = ResourcesCompat.getFont(context, R.font.brand)
//          paint.fontFeatureSettings = Tokens.tabularFigures
//          paint.textSize = TypedValue.applyDimension(COMPLEX_UNIT_SP, Tokens.countdownNumeralSp, metrics)
// Notification: NotificationCompat.Builder(...).setColor(Tokens.light.primary)
```

Storing ARGB `Int`s keeps the object free of Compose. Compose's `Color(Int)` and `Color.toArgb()` convert in both directions. **[inference]**

### Lock screen wallpaper (WallpaperService + Canvas)

- The engine should "only use CPU while it is visible" (`onVisibilityChanged`). **[documented]** https://developer.android.com/reference/android/service/wallpaper/WallpaperService.Engine
- `onComputeColors()` (API 27) is "called by the system when it needs to know what colors the wallpaper is using". Build the result with `WallpaperColors.fromBitmap`, `fromDrawable`, or the three-colour constructor. Call `notifyColorsChanged()` (API 27) when the colours change "significantly". **[documented]** same page
- `WallpaperColors(primary, secondary, tertiary)` is API 27. The constructor with `colorHints` (`HINT_SUPPORTS_DARK_TEXT`, `HINT_SUPPORTS_DARK_THEME`) is **API 31**. "A launcher may set its text color to black" when dark text is hinted. **[documented]** https://developer.android.com/reference/android/app/WallpaperColors
- From Android 12, the system derives dynamic colour from the wallpaper. **[documented]** https://developer.android.com/design/ui/mobile/guides/styles/color. A live wallpaper that returns its brand colours from `onComputeColors()` would therefore feed those colours into the dynamic scheme of every app on the phone, the Countdown app included. **[inference]**: plausible from the docs, not confirmed on a device.
- So on Android 12+, if the app uses dynamic colour and the user sets the app's own wallpaper, the dynamic scheme ends up close to the brand palette anyway. **[inference]**

### Notifications

- "The design of a notification is determined by system templates, and your app defines the contents." The small icon is required. The docs "strongly recommend using system templates". **[documented]** https://developer.android.com/develop/ui/compose/notifications
- `setColor(argb)` (API 21) sets the accent. From Android 12, "the system derives the icon color from the notification color you set in the app". **[documented]** https://developer.android.com/reference/android/app/Notification.Builder and https://developer.android.com/design/ui/mobile/guides/home-screen/notifications
- `setColorized(true)` (API 26) makes `setColor` the background, but "for most styles, the coloring will only be applied if the notification is for a foreground service notification". It is meant only for "high priority ongoing tasks like navigation, an ongoing call". **[documented]** https://developer.android.com/reference/android/app/Notification.Builder. **Alerts** and **Pings** are neither, so they cannot have a coloured background. **[inference]**
- Custom layouts: apps targeting Android 12+ "can't create fully custom notifications"; the system always applies the decorated template. Collapsed custom layouts can be limited to "as little as 48 dp". Use `TextAppearance.Compat.Notification*` styles because the background colour "can vary across devices and versions". **[documented]** https://developer.android.com/develop/ui/views/notifications/custom-notification
- Small icon: Image Asset Studio's "Notification Icons" type generates it, and current Android versions "use the white icon". **[documented]** https://developer.android.com/studio/write/create-app-icons
- What the design system controls in a notification is therefore: one accent colour (`setColor`), the small icon's shape, and the wording. Fonts, sizes and backgrounds belong to the system. The **Time's up** colour can be the accent of a **Time's up** **Alert**. **[inference]**

## 6. Dynamic colour versus a fixed brand palette on API 28+

- Dynamic colour starts at Android 12 (API 31). **[documented]** https://developer.android.com/develop/ui/compose/designsystems/material3. On the Xiaomi device (Android 9) and anything up to Android 11, only a static scheme is possible. **[inference]**
- "Even if you're using dynamic color, we strongly recommend creating a static scheme as a fallback if dynamic color isn't available to the user's device. Otherwise, the system uses the baseline purple color scheme." **[documented]** https://developer.android.com/design/ui/mobile/guides/styles/color
- Material Components' docs say the same: without dynamic colour, M3 falls back to "a purple hue for default accent colors". Custom colours should keep the same luminance level as the role they replace (for example tone 40 for light-theme primary) so the contrast requirements still hold. **[documented]** https://github.com/material-components/material-components-android/blob/master/docs/theming/Color.md
- Google's own NiA sample ships with dynamic colour switched off by default (`disableDynamicTheming = true`) and offers it as a user setting. **[source]** `Theme.kt`, section 3

### Harmonising a custom colour such as Time's up

- Harmonisation answers the question "How do we ensure any particular Reserved color (eg. those used for semantic or brand) looks good next to a user's dynamically-generated color?" `MaterialColors.harmonizeWithPrimary(context, color)` shifts the colour's hue towards `colorPrimary`, which "will leave the input color recognizable". `HarmonizedColorsOptions.createMaterialDefaults()` harmonises the error colours by default. **[documented]** https://github.com/material-components/material-components-android/blob/master/docs/theming/Color.md
- `MaterialColors.harmonize(colorToHarmonize, colorToHarmonizeWith)` works on two plain ARGB ints, with no `Context` or theme needed. **[source]** https://github.com/material-components/material-components-android/blob/master/lib/java/com/google/android/material/color/MaterialColors.java
- The algorithm is `Blend.harmonize(designColor, sourceColor)` in Material Color Utilities. The library's README lists Java availability "via MDC-Android", so on Android you get it by depending on `com.google.android.material:material`. **[source]** https://github.com/material-foundation/material-color-utilities (README and `java/blend/Blend.java`)
- The Android colour guide says "harmonization provides a way to align dynamic user-generated color with custom colors". It also says not to extend the scheme with "too many semantic colors". **[documented]** https://developer.android.com/design/ui/mobile/guides/styles/color
- Harmonisation only matters when the primary comes from dynamic colour. With a fixed palette, pick the **Time's up** tones by hand once. **[inference]**

### Why a fixed palette first

- The lock-screen wallpaper and the notification accent sit outside the Compose theme. Following dynamic colour there would mean reading the system colours yourself (on API 31+ the `android.R.color.system_*` resources) and redrawing when they change. **[inference]** from the `DynamicTonalPalette` source in section 1
- With a fixed palette the app, widgets, wallpaper and notifications match on both test devices. Dynamic colour can be added later as an in-app setting, the way NiA does it, without touching the other surfaces. **[inference]**

## 7. Light and dark theme

- The system dark theme "is available in Android 10 (API level 29) and higher". **[documented]** https://developer.android.com/develop/ui/views/theming/darktheme. On the Android 9 test device there is no platform dark-theme setting, so `isSystemInDarkTheme()` will normally be false there. Whether MIUI on Android 9 sets the night flag through its own dark mode is not established. **[inference]**
- The recommended in-app choices are Light, Dark and "System default (the recommended default option)". On API 31+ use `UiModeManager.setApplicationNightMode`; below that, `AppCompatDelegate.setDefaultNightMode()`. **[documented]** same page
- In Compose, a stored user choice can simply override the `darkTheme` argument of the theme function. **[inference]**
- **Force Dark** (Android 10) automatically darkens a light-themed app that opts in with `android:forceDarkAllowed="true"`. It is not applied to apps whose theme inherits from `DayNight`. **[documented]** same page. A Compose app that provides its own dark scheme and uses a `DayNight` theme for the activity window should not opt in. **[inference]**
- Widgets and custom notification views: test both themes, and avoid assuming a light background, hard-coding text colours or using static-colour icons. Standard notification templates are styled by the system. **[documented]** same page
- Glance resolves `ColorProvider(day, night)` against the context's `uiMode` night flag. **[source]** `DayNightColorProviders.kt`, section 4
- The wallpaper is drawn by the app, so nothing recolours it automatically. The engine's own context carries the `uiMode` night flag, which it can read when it draws. **[inference]**: the wallpaper docs do not describe dark mode at all. Since `HINT_SUPPORTS_DARK_TEXT` is API 31+, Android 9 has no way to tell the lock screen clock whether dark text would suit the wallpaper. **[inference]** from section 5

## 8. Large numerals for time remaining

- Text sizes belong in `sp`. "Don't use sp units for padding", because with nonlinear scaling "4sp + 20sp might not equal 24sp". **[documented]** https://developer.android.com/about/versions/14/features#non-linear-font-scaling
- `sp` is "like the dp unit, but it is also scaled by the user's font size preference". **[documented]** https://developer.android.com/guide/topics/resources/more-resources#Dimension
- *Analogy:* `dp` behaves like CSS `px` (density-independent); `sp` behaves like `rem` that also follows the user's text-size setting.
- Android 14 allows font scaling up to 200% with a nonlinear curve: "large text doesn't scale at the same rate as smaller text". Apps that use `sp` get this automatically, but should still test at 200%. Define line height in `sp` too. **[documented]** same Android 14 page
- So the huge numerals grow less than body text at high font scales, which limits overflow. They still grow, so the layout must handle a wider "04:30:24". **[inference]**
- On Android 9 and 13 font scaling is linear. The nonlinear curve is Android 14+. **[documented]** for the Android 14 start; the behaviour of the two test devices is **[inference]**
- Use the M3 display styles (`displayLarge` 57/64, `displayMedium` 45/52, `displaySmall` 36/44) as the base for numerals. **[documented]** https://developer.android.com/develop/ui/compose/designsystems/material3
- **Tabular figures**: set `fontFeatureSettings = "tnum"` on the numeral `TextStyle` in Compose, and the same string with `Paint.setFontFeatureSettings` on the wallpaper. **[source]**/**[documented]**, section 5. The font has to contain a `tnum` feature, or the digits have to be fixed-width already (Roboto's digits, for instance). **[inference]**: I did not check Roboto's or any brand font's tables.
- Avoiding jitter: with tabular digits, "04:30:24" keeps the same width every second, so it does not shift sideways under centre or end alignment. Also keep the separators and the unit words ("3 months 5 days ·") in separate text runs, so only the clock part changes. **[inference]**
- Font scaling and huge numerals: one option is to cap the numeral size, for example with `sp` limited at a maximum. That works against the user's setting and needs an accessibility judgement. Not researched further. **[inference]**
- Glance cannot apply `tnum` (section 4). Use `FontFamily.Monospace` there, or the `Chronometer` interop. **[inference]**

## 9. Mapping a Figma design system to Compose

### Figma variables and modes → tokens

- Figma variables live in collections and can have several modes ("switch the contexts of designs", for example light and dark). A variable can reference other variables. Variables can be read through the REST API and the Plugin API, and inspected in Dev Mode. Publishing variables to team libraries needs a paid or education plan. **[documented]** https://help.figma.com/hc/en-us/articles/15339657135383-Guide-to-variables-in-Figma
- Mapping: a colour collection with Light and Dark modes becomes `Tokens.light` and `Tokens.dark`; number variables become spacing and radius constants; each variable aliased to a role becomes a role in the token object. **[inference]**
- *Analogy:* this is the same pipeline as Figma variables → design-tokens JSON → CSS custom properties, with Kotlin as the output format.

### Material Theme Builder

- MTB (web and Figma plugin) generates a scheme from a source colour or from core colours, and exports Compose `Color.kt` and `Theme.kt`. **[documented]** https://developer.android.com/develop/ui/compose/designsystems/material3 and https://developer.android.com/design/ui/mobile/guides/styles/color
- The Android colour guide says you can also export "from Material Theme Builder for Figma after updating the Figma style properties". **[documented]** https://developer.android.com/design/ui/mobile/guides/styles/color
- MTB supports "extended color with harmonization". Its README adds that harmonisation "is only to visualize with dynamic color". **[source]** https://github.com/material-foundation/material-theme-builder (README)
- **That GitHub repository is archived** (last pushed May 21, 2025). Whether the hosted web tool and Figma plugin are still maintained is not established. **[source]** for the archived flag, via the GitHub API
- I could not read m3.material.io pages: they render with JavaScript and the fetch returned only the title. So MTB's current Compose export options (contrast-level schemes, how extended colours are exported) are not established.

### Relay (Figma to Compose)

- Every Relay documentation URL I tried (`/jetpack/compose/tooling/relay`, `/develop/ui/compose/tooling/relay`, `/develop/ui/compose/tooling/relay/releases`) now returns HTTP 301 to `/develop/ui/compose/documentation`. **[source]** (HTTP responses observed on 2026-12-19)
- A March 2025 Perficient blog post says Relay was sunset on April 30, 2025. I found no Google announcement to confirm the date. **[community]** https://blogs.perficient.com/2025/03/31/comparing-figma-to-compose-conversion-methods-for-android-development
- Conclusion: do not plan on Relay. **[inference]**

### Figma Code Connect

- Code Connect shows real code snippets in Dev Mode for Figma components. The Jetpack Compose guide now sits under "Legacy Integration Guides" and says "Framework-specific parsers will no longer receive updates or support. Template files are now the only actively maintained way of using Code Connect." **[documented]** https://developers.figma.com/docs/code-connect/compose
- The changelog dates the end of parser support to August 17, 2026 (v1.5.0, July 29, 2026). The newest release is v2.2.0 (December 9, 2026). **[documented]** https://raw.githubusercontent.com/figma/code-connect/main/CHANGELOG.md
- Code Connect documents code for Figma components; it does not generate Compose from designs. For a one-person team where the designer and developer are the same person, it adds little. **[inference]**

### Other official Figma resources

- Google publishes an Android UI Kit and a Now in Android design file on Figma Community. **[documented]** https://developer.android.com/design/ui/mobile/guides/styles/color and https://developer.android.com/develop/ui/compose/glance/build-ui

## 10. Accessibility requirements that belong in the design system

- **Text contrast**: at least 4.5:1 for text smaller than 18sp, or bold text smaller than 14sp; at least 3:1 for other text. **[documented]** https://developer.android.com/guide/topics/ui/accessibility/apps
- **Touch targets**: "at least 48dp×48dp. Larger is even better." Material components such as `Button`, `IconButton`, `Checkbox`, `Switch` and `Surface` enforce this when they are clickable. Custom clickable elements need `sizeIn(minWidth = 48.dp, minHeight = 48.dp)` or `Modifier.minimumInteractiveComponentSize()`. **[documented]** same page and https://developer.android.com/develop/ui/compose/accessibility/api-defaults
- **Tone-based contrast**: dynamic colour "is designed to meet accessibility standards for color contrast". Using the correct on-colour pairs gives accessible contrast; custom components must not mismatch roles. **[documented]** https://developer.android.com/develop/ui/compose/designsystems/material3
- "Colors set to the same tone value aren't accessible for certain accessibility contexts." **[documented]** https://developer.android.com/design/ui/mobile/guides/styles/color
- Build "a light and dark color scheme (and ideally contrast themes)". Never use colour as the only indicator. **[documented]** same page. For **Time's up**, that means pairing the colour with a label or icon, not relying on the colour alone. **[inference]**
- **User contrast setting**: `UiModeManager.getContrast()` (API 34) returns a value in [-1, 1]; you "need to query this only if your application is doing its own rendering and does not rely on the material rendering pipeline". **[documented]** https://developer.android.com/reference/android/app/UiModeManager. The Canvas wallpaper is exactly that kind of rendering. **[inference]**
- From API 34, Compose's dynamic schemes read the system's colour-role resources (section 1). Whether those resources already reflect the user's contrast level, and whether Compose 1.5.0 offers medium/high-contrast static schemes, is not established.
- **Text scaling**: `sp` for text, 200% testing on Android 14+ (section 8), and `@PreviewFontScales` in the catalogue (section 3). **[documented]**

## Recommendation

Right-sized for one developer. All of this is **[inference]** built on the findings above.

1. **Material 3, extended.** Use `MaterialTheme` with your own light and dark `ColorScheme`, a trimmed `Typography` (about five styles plus a numerals style with `"tnum"`), and `Shapes`. Add one `CountdownColors` extended-colour class (Time's up, on-Time's up, and their containers) through `staticCompositionLocalOf`. Spacing goes in a plain `object`. Skip a fully custom system.
2. **Fixed brand palette as the default.** Generate it once with Material Theme Builder (or by hand in Figma) at M3 tones so contrast holds. Leave dynamic colour out of version 1, or add it later as an opt-in setting for Android 12+ in the app only. If added, harmonise Time's up with `MaterialColors.harmonize`.
3. **One `Tokens` object in plain Kotlin** as the single source of truth, holding ARGB ints, numeral `sp` sizes, `"tnum"` and font resource IDs. Compose, Glance (`ColorProviders(light, dark)` plus a standalone `ColorProvider(day, night)` for Time's up), the wallpaper's `Paint`, and `NotificationCompat.setColor` all read from it.
4. **One design-system package or module.** Start as a `designsystem` package inside `:app` with `theme/`, `component/` and `icon/`, in NiA's layout. Split it into a `:core:designsystem` Gradle module only once the widget or wallpaper code lives in its own module and needs it. Wrap the handful of Material components actually used (`CountdownButton`, a `CountdownCard`, a `TimeRemainingText`). NiA's lint check is optional.
5. **Previews are the catalogue.** Give every component `@PreviewLightDark` and `@PreviewFontScales` previews, plus one "catalogue" preview file that shows all components. Add a catalogue app or screenshot tests only if regressions start to hurt, and then check the AGP test-suites route first, since the standalone screenshot plugin is no longer maintained.
6. **Figma:** use variables with Light/Dark modes that mirror `Tokens` one-to-one, and copy values across by hand or with a small script. Do not depend on Relay or Code Connect.
7. **Accessibility in the kit itself:** text contrast of 4.5:1 or 3:1 checked for every token pair, including Time's up on surface; 48dp minimum targets; `sp` everywhere for text; Time's up always shown with a label as well as a colour.

## Not established

- Material 3 Expressive: which APIs are stable in `material3` 1.5.0, and whether to use them.
- What Material Theme Builder's Compose export currently contains (contrast-level schemes, extended colours), and whether the web tool and Figma plugin are still maintained now that the GitHub repo is archived. m3.material.io could not be read.
- The official date and notice of Relay's shutdown. The docs are gone; the only date found is a community post.
- Whether a live wallpaper's `onComputeColors()` result drives the system's dynamic colour on Android 12+ in practice, including on Samsung One UI.
- Whether the API 34+ system colour resources (and therefore Compose's dynamic schemes) follow the user's contrast setting, and whether Compose offers medium/high-contrast static schemes.
- Whether MIUI on Android 9 exposes a dark mode that sets the `uiMode` night flag for apps, widgets and the wallpaper.
- Whether a custom font, or `android:fontFeatureSettings`, works inside a `RemoteViews` layout embedded through Glance's `AndroidRemoteViews`.
- Whether Roboto and the chosen brand font have `tnum` or fixed-width digits by default.
- The AGP test-suites screenshot setup; I did not read that page.

## Open questions

For the owner:

- Brand colours: is there a brand primary colour already, or should one be picked? And what hue should **Time's up** use: red like `error`, or something softer so **Time elapsed** does not feel like a failure?
- Should dynamic colour be offered at all, or should the app always look the same everywhere?
- Brand typeface, or Roboto/system? A custom font cannot reach Glance widgets, and the numerals would look different on the home screen.
- Will designs live in Figma first, or will screens be designed directly in Compose previews?
- Should the app offer its own Light/Dark/System setting, or always follow the system?

Only a device can settle:

- How the wallpaper's colours and dark-text needs behave on the Xiaomi (Android 9, no `colorHints`) and the Samsung (Android 13) lock screens.
- How 200% font scaling affects the numerals on an Android 14+ device or emulator (neither test device runs Android 14).
- How Samsung One UI and MIUI render `setColor` on **Alerts** and **Pings**, and whether they show the small icon tinted.
- Whether the Glance widget's `FontFamily.Monospace` digits and the wallpaper's `"tnum"` digits look consistent enough side by side.
