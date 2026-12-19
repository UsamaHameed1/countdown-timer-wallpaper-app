# Android project structure: how to lay out a small app so it stays easy to grow

Research for issue #16. Researched 2026-12-19 against the live developer.android.com architecture, modularization, Navigation 3, Hilt, Room, DataStore, background work and build pages; the Now in Android, architecture-samples, architecture-templates and SociaLite repositories on GitHub; Gradle 9.9 docs; Google Play's target API pages; and the ktlint, detekt, Spotless and GitHub Actions docs.

Every claim carries one of these labels:

- **[documented]**: stated in official Android, Kotlin, Gradle, Google Play or tool documentation.
- **[reference project]**: read from an official Google sample repository (Now in Android, architecture-samples, architecture-templates or SociaLite); not stated in the docs.
- **[community]**: reported by developers only; no primary source found.
- **[inference]**: my reasoning from the above; not tested in a project.

## Answer

**Use Google's layered architecture, without the parts a small app does not need.** Build a UI layer (Compose screens, one ViewModel per screen) and a data layer (repositories over Room and DataStore). Data flows down as `StateFlow`, events flow up as function calls. Google calls the domain layer optional and recommends it "in big apps". Skip use-case classes for now, with one exception: the plain Kotlin code that turns a deadline and the current time into time remaining or **Time elapsed**. The app's screens, the wallpaper, the widgets and the notifications all need it, which is exactly the "reused by multiple" case the docs give for a domain class.

**Start with two Gradle modules, not Now in Android's layout.** Use `:app` (screens, data, wallpaper service, widget, receivers) and `:core:designsystem` (theme, tokens and reusable composables). Inside `:app`, package by feature. Google's modularization guide warns that going "too fine-grained" adds overhead and that small projects may not gain from it. Its own single-module starter template (architecture-templates `base`) has just `data` and `ui` packages. Add a version catalog from day one. Add convention plugins only when three or more Android modules repeat the same build setup.

**Use Hilt for dependency injection.** It is Google's recommended library. This app meets the docs' bar for using it ("multiple screens with ViewModels"). Hilt also covers every entry point the app has: `@AndroidEntryPoint` works on a `Service` (and `WallpaperService` is a `Service`) and on a `BroadcastReceiver`, and a Glance widget can reach the same singletons through an `@EntryPoint`.

**Use Navigation 3.** It has been stable since November 2025 (1.2.2 is current). The architecture recommendations now name it for single-activity apps, and the Navigation 2 release page says that library is in maintenance mode.

**Make Room the single source of truth for Countdowns, and read it from every entry point through the same repository.** The app screens, the wallpaper service, the Glance widget and the alarm receivers each ask the repository for a `Flow` or call a `suspend` function. Keep every component in the app's default process. Then neither Room nor DataStore needs multi-process mode.

**Build and tooling:** Kotlin DSL build files, a version catalog, AGP 9.5 (built-in Kotlin, KSP instead of kapt), `minSdk = 28`, `targetSdk = 36` (Google Play's requirement since 31 August 2026). Format with Spotless running ktlint. Run Android Lint and unit tests on GitHub Actions with `gradle/actions/setup-gradle`. Leave detekt out until 2.0 is stable.

## 1. App architecture: layers, data flow and state holders

### What the terms mean, in web, Flutter and Expo terms

- **Layers.** The UI layer is your widgets/components plus their controllers. The data layer is your repositories and services. An optional domain layer sits between them, like shared helpers that several screens call. **[inference]**
- **ViewModel.** A screen-scoped store or controller, similar to a `ChangeNotifier` or Bloc tied to a route, or a Zustand store scoped to a screen. The key difference: Android destroys and recreates the screen's `Activity` on rotation and other configuration changes, and the ViewModel survives that. **[documented]** https://developer.android.com/topic/architecture/ui-layer/stateholders
- **`StateFlow` and `collectAsStateWithLifecycle`.** A `StateFlow` is an observable value, like a `ValueNotifier` or an RxJS `BehaviorSubject`. Collecting it "with lifecycle" is like a `StreamBuilder` that pauses when the app is in the background. **[inference]**
- **Repository.** The one class each screen asks for a type of data, like a service module in a React app that hides whether data comes from SQLite or storage. **[inference]**

### Official recommendation

- Every app needs at least a UI layer and a data layer. The domain layer is "optional" and should be used "only when needed", for complexity or reuse. **[documented]** https://developer.android.com/topic/architecture
- Priorities on the recommendations page: a clearly defined data layer and UI layer are "Strongly recommended". A domain layer is "Recommended in big apps". Repositories are strongly recommended "even if they contain only a single data source". **[documented]** https://developer.android.com/topic/architecture/recommendations
- The same page says that in small apps you can put data layer types in a `data` package or module, and UI types in a `ui` package or module. **[documented]** same page
- Follow unidirectional data flow: ViewModels expose UI state through an observable and receive actions through method calls. **[documented]** same page
- Use ViewModels only at screen level. Use plain state holder classes in reusable UI components. Don't use `AndroidViewModel`, and don't pass `Activity`, `Context` or `Resources` into a ViewModel. **[documented]** same page
- Expose one `uiState` as a `StateFlow`, built with `stateIn` and `WhileSubscribed(5000)` when the data is a stream. **[documented]** same page
- Don't send one-off events from the ViewModel to the UI. Handle the event in the ViewModel and update state instead. **[documented]** same page
- Don't store app data in app components (activities, services, receivers). The OS can start them "out of order" and destroy them at any time. **[documented]** https://developer.android.com/topic/architecture
- Each data type has one owner, the single source of truth. In an offline-first app it is "typically a database". **[documented]** same page
- Expose `suspend` functions for one-shot operations and `Flow`s for data that changes over time. **[documented]** https://developer.android.com/topic/architecture/data-layer
- Forcing all UI access through use cases has a "potentially significant disadvantage": you write use cases that are just pass-through calls. Add them "only when required". **[documented]** https://developer.android.com/topic/architecture/domain-layer
- The domain layer can also be used by services and the `Application` class, not only by ViewModels. **[documented]** same page
- State holders are "not strictly necessary". Simple UIs may keep their logic inline. **[documented]** https://developer.android.com/topic/architecture/ui-layer/stateholders
- Don't pass a ViewModel down into child composables. Pass state down and events up. **[documented]** same page

### What the reference projects do

- Now in Android has three layers (data, domain, UI). Its use cases combine repository data; events go straight from the UI to repositories, not through use cases. **[reference project]** https://github.com/android/nowinandroid/blob/main/docs/ArchitectureLearningJourney.md
- architecture-samples (a to-do app) uses Compose, one ViewModel per screen, Flow, a repository with a Room data source, and Hilt. Its top-level packages are feature folders (`addedittask`, `statistics`, `taskdetail`, `tasks`) plus `data`, `di` and `util`. **[reference project]** https://github.com/android/architecture-samples and https://github.com/android/architecture-samples/tree/main/app/src/main/java/com/example/android/architecture/blueprints/todoapp

### Lighter option for one person

- UI layer plus data layer, one ViewModel per screen, repositories over Room. No use-case classes by default. **[inference]** from the pages above
- Make one exception: a small plain-Kotlin class (for example `CountdownClock`) that computes time remaining, **Time's up** and **Time elapsed** from a deadline and "now". It has no Android imports, so it is trivial to unit test with a fake clock, and the wallpaper, widget, notifications and screens all reuse it. This matches the docs' reason for a domain class: logic "reused by multiple" consumers, including services. **[inference]**
- Repositories and data sources can be merged into one class while there is a single source. The docs allow this, with the note to split them if a second source appears. **[documented]** https://developer.android.com/topic/architecture/data-layer

### When the heavier option pays off

- Add use-case classes when the same business rule is copied into a second ViewModel, or when one ViewModel combines several repositories and gets hard to read. Those are the two triggers the docs name. **[documented]** https://developer.android.com/topic/architecture/recommendations
- Add separate model classes per layer only when a data source's shape differs from what the app needs. The docs call per-layer models "Recommended" in complex apps. **[documented]** same page and https://developer.android.com/topic/architecture/data-layer

### Effect on testability

- The docs recommend unit tests for ViewModels and repositories, and fakes over mocks. Constructor-injected repositories behind interfaces are what make fakes easy. **[documented]** https://developer.android.com/topic/architecture/recommendations

## 2. Project structure: modules and packages

### What the terms mean

- **Gradle module.** A package in a monorepo: a pubspec package in a Melos workspace, or a workspace package in pnpm. Each has its own build file and can hide its internals with Kotlin's `internal` keyword. **[inference]**
- **App, library and Kotlin-only modules.** The app module produces the installable app. Android library modules hold code and resources for other modules. Plain Kotlin/JVM modules have no Android resources or manifest and carry less overhead. **[documented]** https://developer.android.com/topic/modularization/patterns

### Official recommendation

- Modularization brings reusability, strict visibility control and Play Feature Delivery. Scalability, encapsulation, testability and build time are benefits that other techniques can also give. **[documented]** https://developer.android.com/topic/modularization
- Pitfalls: "too fine-grained" adds build complexity and boilerplate; "too coarse-grained" becomes a monolith. "It doesn't always make sense to modularize your project", and size is "a dominating factor". **[documented]** same page
- "In a small project it's ok to put the data layer inside a single module." **[documented]** same page
- If you need reusability, strict visibility or Play Feature Delivery, modularization is "a necessity". Otherwise it is "worth considering". **[documented]** same page
- Common module types: data modules, feature modules (one screen or a few related screens), an app module that owns root navigation, common/core modules (a UI module for a shared widget collection and theming is the first example), and test modules. **[documented]** https://developer.android.com/topic/modularization/patterns
- Prefer `implementation` over `api`, and prefer Kotlin/JVM modules over Android modules where possible. **[documented]** same page
- Pass IDs, not objects, between features, and let each feature load the data from a shared data module. **[documented]** same page

### What Now in Android does, and what it says about it

- Modules: `app`; `feature:*:api` and `feature:*:impl` pairs; `core:*` (data, database, network, model, ui, designsystem and others); plus `sync`, `benchmark`, test modules and a design-system catalog app, `app-nia-catalog`. **[reference project]** https://github.com/android/nowinandroid/blob/main/docs/ModularizationLearningJourney.md
- The document calls this "a general guideline", "not an unchangeable structure applicable to all cases", and describes balancing "overmodularizing a relatively small app" against showing a pattern for a much larger codebase. **[reference project]** same page
- Inside `app`, packages are `di`, `navigation`, `ui` and `util`. **[reference project]** https://github.com/android/nowinandroid/tree/main/app/src/main/kotlin/com/google/samples/apps/nowinandroid
- Google's starter template has two branches: `base` ("single module") and `multimodule`. The `base` branch's code sits in `data` and `ui` packages plus an `Application` class. **[reference project]** https://github.com/android/architecture-templates and https://github.com/android/architecture-templates/tree/base/app/src/main/java/android/template

### Packaging by feature or by layer

- The Android docs do not prescribe one. Their small-app advice names a `data` package and a `ui` package; architecture-samples groups UI by feature inside one module. **[documented]** https://developer.android.com/topic/architecture/recommendations and **[reference project]** architecture-samples tree above
- Kotlin's conventions only ask that directories follow packages, with the common root package omitted. **[documented]** https://kotlinlang.org/docs/coding-conventions.html
- A layout that fits both: `data/` (Room, DataStore, repositories), `domain/` (the countdown time logic), and feature packages for each screen (`countdownlist/`, `countdownedit/`, `pinned/`, `settings/`), plus `wallpaper/`, `widget/` and `notifications/` for the non-screen entry points. **[inference]**

### The design system as a module

- The patterns guide names a UI module for shared components and theming as a common module type, so a rebrand does not mean "a painful refactor". **[documented]** https://developer.android.com/topic/modularization/patterns
- Now in Android has `core:designsystem` and a separate catalog app that shows its components. **[reference project]** https://github.com/android/nowinandroid/blob/main/docs/ModularizationLearningJourney.md
- A separate `:core:designsystem` module means screens can only use what the design system exposes, and the design system cannot reach into screens. With packages only, that boundary is a convention. **[inference]** from the "strict visibility control" benefit above
- Glance widgets cannot reuse ordinary Compose components, so the design-system module would serve the app screens. Colour and type tokens could still be shared with the widget and the wallpaper's canvas drawing. **[documented]** for the Glance limit, https://developer.android.com/develop/ui/compose/glance; **[inference]** for token sharing

### Lighter option for one person

- Two modules: `:app` and `:core:designsystem`. Everything else is packages inside `:app`. **[inference]**
- If even that feels heavy, one `:app` module with a `designsystem` package is also within Google's guidance for small apps. **[inference]** from the pages above

### When the heavier option pays off

- Split out a `:core:data` module when something other than `:app` needs the data layer, for example a second app (Wear OS) or a catalog app that shows real data. **[inference]** from "Reusability" and app-module guidance in https://developer.android.com/topic/modularization/patterns
- Split out a plain Kotlin `:core:domain` module when you want the time logic compiled and tested without Android at all. **[inference]** from "Prefer Kotlin & Java modules" in the same page
- Feature modules pay off when build times hurt or several people work in parallel. Neither applies to a one-person app with a handful of screens today. **[inference]** from https://developer.android.com/topic/modularization

## 3. Dependency injection

### What the terms mean

- Hilt is like `get_it` or `provider` in Flutter, or a React context of services, except that the wiring is generated at compile time and checked before the app runs. A missing dependency is a build error, not a runtime crash. **[documented]** for the compile-time checking, https://developer.android.com/training/dependency-injection/hilt-android
- `@AndroidEntryPoint` marks an Android class that the OS creates (an Activity, Service or BroadcastReceiver), so Hilt can fill its `@Inject` fields. **[documented]** same page

### Official recommendation

- "Use the dependency injection pattern and the Hilt library in Android apps." **[documented]** https://developer.android.com/topic/architecture
- The recommendations page grades Hilt as "Recommended": use Hilt or manual DI in simple apps, and Hilt if the project has multiple screens with ViewModels, uses WorkManager, or scopes ViewModels to the back stack. **[documented]** https://developer.android.com/topic/architecture/recommendations
- Hilt supports `Application`, `ViewModel`, `Activity`, `Service` and `BroadcastReceiver`. In Compose you annotate only the root activity. **[documented]** https://developer.android.com/training/dependency-injection/hilt-android
- Broadcast receivers get no component of their own; Hilt injects them "directly from `SingletonComponent`". **[documented]** same page
- For classes Hilt does not support, define an `@EntryPoint` interface and read it with `EntryPointAccessors.fromApplication`. **[documented]** same page
- Hilt uses KSP for code generation in the setup snippet, and Java 17. **[documented]** same page
- `hiltViewModel()` for Compose now lives in `androidx.hilt:hilt-lifecycle-viewmodel-compose`, which works with both Navigation Compose and Navigation 3. **[documented]** https://developer.android.com/training/dependency-injection/hilt-jetpack and https://developer.android.com/jetpack/androidx/releases/hilt

### Versions

- Dagger/Hilt 2.61 is the release marked "Latest" on GitHub. The Hilt setup page's snippet still shows 2.57.1. **[documented]** https://github.com/google/dagger/releases and https://developer.android.com/training/dependency-injection/hilt-android
- AndroidX Hilt extensions: 1.4.0 stable, 1 July 2026. **[documented]** https://developer.android.com/jetpack/androidx/releases/hilt

### Lighter option for one person

- Manual DI: an `AppContainer` class created in your `Application` subclass, holding the database and repositories, and `ViewModel` factories built from it. **[documented]** https://developer.android.com/training/dependency-injection/manual
- The same page recommends Hilt over manual DI "when possible", and lists the costs of manual DI: hand-written factories and hand-managed scopes. **[documented]** same page
- In this app, manual DI would mean each entry point (activity, wallpaper service, widget, two or three receivers) casts `applicationContext` to the app class to reach the container. **[inference]**

### Alternatives, briefly

- **Koin** (version 4.2 docs): a runtime DSL started with `startKoin` in `Application.onCreate()`, with optional annotations and a compiler-plugin DSL for more compile-time checking. **[documented]** https://insert-koin.io/docs/reference/koin-android/start
- **Metro**: a compile-time DI framework built as a Kotlin compiler plugin, drawing on Dagger, Anvil and kotlin-inject. Its docs warn that "Kotlin compiler plugin APIs are unstable", so a Kotlin update can require a Metro update. Latest release 1.6.1, with Hilt interop work in recent releases. **[documented]** https://zacsweers.github.io/metro/latest/ and https://github.com/ZacSweers/metro/releases
- Neither appears in Google's architecture docs or the reference projects I read. Every DI snippet in the Android docs used for this research is Hilt or manual. **[inference]** from the pages above

### Recommendation for this app, and when Hilt pays off

- Hilt pays off as soon as there are several screens with ViewModels and several OS-created entry points. This app has both at v1, so the heavier option is already the right one. **[inference]** from the recommendations page's own criteria
- Hilt's cost is a code-generation step (KSP) and a small set of annotations to learn. **[inference]**

## 4. Navigation in Compose

### What the terms mean

- Navigation 3 treats the back stack as a list you own, like an array of routes in React state: push a key to go forward, remove the last to go back. `NavDisplay` renders whatever is on top. **[documented]** https://developer.android.com/guide/navigation/navigation-3/basics

### Official recommendation and status

- "Use a single-activity application. Strongly recommended. Use Navigation 3 to navigate between screens and deep link to your app if your app has more than one screen." **[documented]** https://developer.android.com/topic/architecture/recommendations
- Navigation 3 1.0.0 went stable on 19 November 2025. Current stable is 1.2.2 (18 November 2026); 1.3.0-alpha07 is the latest alpha. **[documented]** https://developer.android.com/jetpack/androidx/releases/navigation3
- The Navigation (2.x) release page carries a caution: the library "is in maintenance mode and will only receive critical fixes; new features are not planned". Latest stable is 2.10.2 (23 September 2026). **[documented]** https://developer.android.com/jetpack/androidx/releases/navigation
- The general Navigation guide page still describes Navigation Compose 2.x for Compose apps. The two pages disagree in emphasis; the recommendations page and release notes are the newer signals. **[documented]** https://developer.android.com/guide/navigation; **[inference]** for which signal is newer
- Keys must implement `NavKey` and be `@Serializable` for `rememberNavBackStack` to survive process death. **[documented]** https://developer.android.com/guide/navigation/navigation-3/save-state
- ViewModels are scoped to a back-stack entry with `rememberViewModelStoreNavEntryDecorator()` from `androidx.lifecycle:lifecycle-viewmodel-navigation3`. `hiltViewModel()` works inside each entry. **[documented]** same page and https://developer.android.com/training/dependency-injection/hilt-jetpack
- Navigation 3 needs `compileSdk` 36 and `minSdk` 23 or higher. The app's `minSdk` 28 satisfies this. **[documented]** https://developer.android.com/guide/navigation/navigation-3/migration-guide
- Google's single-module starter template now uses Navigation 3 (1.2.0) with no Navigation 2 dependency. Now in Android lists Navigation 3 1.2.0 in its version catalog. **[reference project]** https://raw.githubusercontent.com/android/architecture-templates/base/gradle/libs.versions.toml and https://raw.githubusercontent.com/android/nowinandroid/main/gradle/libs.versions.toml

### Lighter option for one person

- Navigation 3 is already the light option: a `NavBackStack`, an `entryProvider` with one `entry<Key>` per screen, and the ViewModel decorator. No graph DSL. **[inference]** from the basics page
- Most older tutorials and Stack Overflow answers use Navigation Compose 2.x (`NavHost`, `NavController`). Expect to translate them. **[inference]**

### When the heavier option pays off

- The Navigation 3 recipes repository covers bottom sheets, modular navigation with Hilt-injected destinations, ViewModel arguments and returning results. Reach for these only when a screen needs them. **[documented]** https://developer.android.com/guide/navigation/navigation-3/migration-guide (links to https://github.com/android/nav3-recipes)
- Deep links (for example, from an **Alert** notification to a Countdown's screen) use Navigation 3's `DeepLinkMatcher` APIs, added in 1.2.0. **[documented]** https://developer.android.com/jetpack/androidx/releases/navigation3

## 5. On-device storage and one source of truth for every entry point

### What the terms mean

- **Room** is a typed layer over SQLite, like Drift in Flutter or `expo-sqlite` with an ORM. Queries are checked at compile time and can return `Flow`s that re-emit when tables change. **[documented]** https://developer.android.com/training/data-storage/room
- **DataStore** is the replacement for `SharedPreferences`, like `shared_preferences` or AsyncStorage but asynchronous and transactional, and exposed as a `Flow`. **[documented]** https://developer.android.com/topic/libraries/architecture/datastore

### Official recommendation

- Use Room for large or queryable data that needs partial updates or referential integrity. Use DataStore for small data that is only read and written whole, such as preferences. **[documented]** https://developer.android.com/topic/architecture/data-layer
- "Never create more than one instance of `DataStore` for a given file in the same process." Create it once and reuse it. **[documented]** https://developer.android.com/topic/libraries/architecture/datastore
- Multi-process DataStore exists since 1.1.0, through `MultiProcessDataStoreFactory`. Don't mix single- and multi-process access to one file. **[documented]** same page
- For Room in one process, use a single database instance. If the app runs in several processes, call `enableMultiInstanceInvalidation()`. **[documented]** https://developer.android.com/training/data-storage/room
- All components run in the app's default process unless a component sets `android:process`. **[documented]** https://developer.android.com/guide/topics/manifest/service-element
- Keep DataStore and Room behind repositories, and expose them to Compose through a ViewModel, not directly from composables. **[documented]** https://developer.android.com/topic/libraries/architecture/datastore

### Versions

- Room 3.0 (package `androidx.room3`) went stable on 1 July 2026; 3.0.3 is current and 3.1.0-rc01 is out. It requires KSP, generates Kotlin only, and makes all database operations coroutine-based. It uses a new package so it can coexist with Room 2.x, which other libraries such as WorkManager depend on. **[documented]** https://developer.android.com/jetpack/androidx/releases/room3
- The Room setup page now shows Room 3.0.3. **[documented]** https://developer.android.com/training/data-storage/room
- Room 2.8.5 (9 September 2026) is the latest 2.x. Its release page does not mention maintenance mode. **[documented]** https://developer.android.com/jetpack/androidx/releases/room
- Both reference projects still use Room 2.8 (Now in Android 2.8.3, architecture-templates 2.8.5). **[reference project]** version catalogs linked in section 4
- DataStore 1.3.0 is the version in the setup snippets. **[documented]** https://developer.android.com/topic/libraries/architecture/datastore

### How each entry point reaches the same data

| Entry point | What it is, in web/Flutter terms | How it gets dependencies | How it reads data |
|---|---|---|---|
| `MainActivity` and screens | The app shell and its routes | `@AndroidEntryPoint` on the activity; `hiltViewModel()` per screen **[documented]** https://developer.android.com/training/dependency-injection/hilt-android | ViewModel turns repository `Flow`s into `StateFlow` UI state **[documented]** https://developer.android.com/topic/architecture/recommendations |
| `WallpaperService` | A separate native surface the OS hosts, like an app extension | `WallpaperService` extends `Service` **[documented]** https://developer.android.com/reference/android/service/wallpaper/WallpaperService, and Hilt supports `Service` **[documented]**, so `@AndroidEntryPoint` should apply **[inference]** | The engine collects the repository's Pinned Countdown `Flow` while visible **[inference]** |
| Glance widget | A UI the launcher renders from instructions the app sends | No Hilt support for `GlanceAppWidget`. The official SociaLite sample reads a `@Singleton` repository through a Hilt `@EntryPoint` installed in `SingletonComponent` **[reference project]** https://raw.githubusercontent.com/android/socialite/main/app/src/main/java/com/google/android/samples/socialite/widget/model/WidgetModelRepository.kt. Its `GlanceAppWidgetReceiver` uses `@AndroidEntryPoint` **[documented]** https://developer.android.com/codelabs/glance | Reads app state from the repository inside its content. "App widgets should be passive"; the app must call `update` or `updateAll` when data changes **[documented]** https://developer.android.com/develop/ui/compose/glance/glance-app-widget |
| Alarm and boot `BroadcastReceiver`s | An OS event handler, like a headless task | `@AndroidEntryPoint`; injected from `SingletonComponent` **[documented]** https://developer.android.com/training/dependency-injection/hilt-android | Calls a `suspend` repository function inside `goAsync()`, finishing in under 10 seconds **[documented]** https://developer.android.com/develop/background-work/background-tasks/broadcasts |

- Because the repository is a Hilt `@Singleton` and Room is one instance, every entry point in the process reads the same data and sees the same updates. **[inference]** from the Hilt scoping rules, https://developer.android.com/training/dependency-injection/hilt-android
- After any write (create, edit, mark completed, **Reactivate**, pin), the repository or a small "surfaces updater" class should refresh the widgets and reschedule the alarms. Room's `Flow` covers the screens and the wallpaper on its own. **[inference]** from the Glance update guidance above

### Lighter option for one person

- Room for Countdowns, their **Alerts** and **Pings**, and the **Pinned Countdown** order. Preferences DataStore for a few app settings. Everything in the default process, so no multi-process setup. **[inference]**
- An even lighter variant: keep settings in a one-row Room table and drop DataStore. One storage technology, one migration story. The docs' guidance favours DataStore for preferences, so this is a trade-off, not a rule. **[inference]**

### When the heavier option pays off

- Multi-process DataStore and Room multi-instance invalidation pay off only if a component is moved to its own process with `android:process`. Nothing in this app's design needs that. **[inference]** from the DataStore and Room pages above
- Separate data sources and per-layer models pay off if a second source appears, such as a backup file import or a future sync. **[documented]** https://developer.android.com/topic/architecture/data-layer

## 6. Background work entry points

### What the terms mean

- Android entry points are declared in the **manifest**, the equivalent of `app.json` or `Info.plist`. Activities, services and receivers declared there can each start the app process on their own, with no screen showing. **[documented]** https://developer.android.com/topic/architecture and https://developer.android.com/develop/background-work/background-tasks/broadcasts
- So `Application.onCreate()` runs for a widget update or an alarm, not only when the person opens the app. Code that must always run belongs there or in Hilt singletons, never only in `MainActivity`. **[inference]** from the same pages

### Official recommendation

- Three kinds of background work: asynchronous work (coroutines; stops when the app stops), task scheduling APIs (WorkManager, "in most cases" the best option), and foreground services. **[documented]** https://developer.android.com/develop/background-work/background-tasks
- For work triggered by an alarm or broadcast that finishes in a few seconds, use asynchronous work. For longer work, schedule a task. **[documented]** same page
- A manifest-declared receiver object is valid only for one `onReceive` call. `goAsync()` lets work move off the main thread but the system still expects it done in under 10 seconds. **[documented]** https://developer.android.com/develop/background-work/background-tasks/broadcasts
- Don't send broadcasts to your own process as an event bus. Use `Flow`s, a shared ViewModel or callbacks, and do alarm work directly in the alarm handler or business classes. **[documented]** same page
- Exact alarms (`setExactAndAllowWhileIdle`, `setAlarmClock`) need the exact-alarm permission on Android 12+. When that permission is granted, the app gets a broadcast and should reschedule its exact alarms. **[documented]** https://developer.android.com/develop/background-work/services/alarms
- All alarms are cancelled on shutdown. Reschedule them from an `ACTION_BOOT_COMPLETED` receiver. **[documented]** same page
- For business-critical work that must survive process death, the data layer guide recommends WorkManager, wrapped in a "tasks data source" that the repository calls. **[documented]** https://developer.android.com/topic/architecture/data-layer
- WorkManager workers get Hilt dependencies through `@HiltWorker` and `HiltWorkerFactory`, which needs a custom WorkManager configuration. **[documented]** https://developer.android.com/training/dependency-injection/hilt-jetpack

### How this fits the app

- **Alerts and Pings:** one scheduler class owns every `AlarmManager` call. The alarm receiver posts the notification by reading the repository and the time logic, then asks the scheduler for the next alarm. The boot receiver and the exact-alarm-permission receiver call the same "reschedule everything" function. **[inference]** from the alarms and broadcasts pages
- **Widgets:** Glance itself runs updates through WorkManager. The app does not need its own WorkManager setup to use Glance. The `provideGlance` reference says it runs as a `CoroutineWorker`. **[documented]** https://developer.android.com/reference/kotlin/androidx/glance/appwidget/GlanceAppWidget; **[inference]** for "no setup needed"
- **Wallpaper:** a `WallpaperService` is a bound service the system keeps running while the wallpaper is set. It is a long-lived reader of data, not background work to schedule. **[inference]** from https://developer.android.com/reference/android/service/wallpaper/WallpaperService

### Lighter option for one person

- No WorkManager of the app's own. Alarms plus receivers that do a few seconds of work each. **[inference]**

### When the heavier option pays off

- Add WorkManager (and `hilt-work`) when some work must retry or survive process death and is not tied to an exact time, for example rebuilding many widgets after a restore. **[documented]** for WorkManager's role, https://developer.android.com/topic/architecture/data-layer; **[inference]** for the example

## 7. Build setup

### What the terms mean

- **Gradle Kotlin DSL** (`build.gradle.kts`): build files written in Kotlin, like a typed `package.json` plus build scripts. **[documented]** https://developer.android.com/build/migrate-to-kotlin-dsl
- **Version catalog** (`gradle/libs.versions.toml`): one shared file of library and plugin versions, like a pnpm catalog or a shared versions file. Modules refer to `libs.androidx.room.runtime` instead of a string. **[documented]** https://developer.android.com/build/migrate-to-catalogs
- **Convention plugin:** shared build setup packaged as a Gradle plugin, like a shared `tsconfig` or ESLint base config package that every workspace package extends. **[documented]** https://docs.gradle.org/current/userguide/sharing_build_logic_between_subprojects.html
- **Build variants:** build types (`debug`, `release`) times product flavors, like Flutter flavors or Expo app variants. **[documented]** https://developer.android.com/build/build-variants

### Official recommendation

- New Android Studio projects use the Kotlin DSL by default since Giraffe. **[documented]** https://developer.android.com/build/migrate-to-kotlin-dsl
- Keep the catalog in `gradle/libs.versions.toml` with `[versions]`, `[libraries]` and `[plugins]` sections. Use dash-case names. **[documented]** https://developer.android.com/build/migrate-to-catalogs
- Use version catalogs and convention plugins to keep module configuration consistent once modules multiply. **[documented]** https://developer.android.com/topic/modularization/patterns
- Gradle calls `allprojects {}`/`subprojects {}` cross-configuration "an improper way" to share logic. It recommends convention plugins in `buildSrc` or in an included build such as `build-logic`. **[documented]** https://docs.gradle.org/current/userguide/sharing_build_logic_between_subprojects.html
- Now in Android keeps its convention plugins in a `build-logic` included build. They are additive and single-purpose; one-off module logic stays in that module's build file. **[reference project]** https://github.com/android/nowinandroid/blob/main/build-logic/README.md

### Android Gradle plugin, Kotlin and annotation processing

- AGP 9.5 is the current release line (patch 9.5.3 listed). It needs Gradle 9.6.0 or higher and JDK 17, and supports up to API 37. **[documented]** https://developer.android.com/build/releases/gradle-plugin
- Since AGP 9.0, Kotlin support is built in. Don't apply `org.jetbrains.kotlin.android`; doing so fails the build. AGP 9.0 to 9.5 bring in Kotlin Gradle plugin 2.2.10 by default. **[documented]** https://developer.android.com/build/migrate-to-built-in-kotlin
- `kotlin-kapt` is incompatible with built-in Kotlin. Use KSP (Hilt and Room both support it; Room 3 requires it). **[documented]** same page and https://developer.android.com/jetpack/androidx/releases/room3
- Reference versions: Now in Android uses AGP 9.3.2 and Kotlin 2.3.0; architecture-templates uses AGP 9.4.1 and Kotlin 2.4.20. **[reference project]** version catalogs linked in section 4

### SDK levels and Google Play policy

- Since 31 August 2026, new apps and app updates must target Android 16 (API 36) or higher. The extension window ended 1 November 2026. **[documented]** https://developer.android.com/google/play/requirements/target-sdk and https://support.google.com/googleplay/android-developer/answer/11926878
- Neither page names a 2027 requirement yet. **[documented]** same pages
- Now in Android sets `targetSdk = 36` in its application convention plugin. **[reference project]** https://raw.githubusercontent.com/android/nowinandroid/main/build-logic/convention/src/main/kotlin/AndroidApplicationConventionPlugin.kt
- AndroidX Hilt 1.4.0-beta01 notes that Compose now compiles against API 37, which needs AGP 9.2 or higher. **[documented]** https://developer.android.com/jetpack/androidx/releases/hilt
- Plan: `minSdk = 28`, `targetSdk = 36`, `compileSdk` set to whatever the chosen AndroidX versions require (36 or 37). **[inference]**

### Build variants

- `debug` and `release` exist by default; `debug` is signed with a generic debug key. **[documented]** https://developer.android.com/build/build-variants
- `applicationIdSuffix = ".debug"` lets the debug build install next to the Play build. **[documented]** same page
- Now in Android adds `demo`/`prod` flavors because it has a backend. This app has none, so it needs no flavors. **[reference project]** https://github.com/android/nowinandroid; **[inference]** for this app

### Lighter option for one person

- Kotlin DSL, one version catalog, two modules with plain `build.gradle.kts` files, no `build-logic`. **[inference]**

### When the heavier option pays off

- Add a `build-logic` included build with one Android-library convention plugin when a third Android module appears and the same `android {}` block is copied a third time. **[inference]** from the modularization and Gradle pages above

## 8. Code quality tooling and CI

### What the tools are, in web terms

- **Android Lint** is like ESLint with Android-specific rules: missing API-level checks, manifest problems, accessibility, performance. **[documented]** https://developer.android.com/studio/write/lint
- **ktlint** is Prettier and a style linter in one: "An anti-bikeshedding Kotlin linter with built-in formatter", configured through `.editorconfig`. **[documented]** https://github.com/pinterest/ktlint
- **Spotless** is a Gradle runner for formatters, like `lint-staged` plus Prettier. `spotlessCheck` fails the build; `spotlessApply` fixes the files. It can run ktlint on `.kt` and `.gradle.kts` files. **[documented]** https://github.com/diffplug/spotless/tree/main/plugin-gradle
- **detekt** is like ESLint's complexity and code-smell rules for Kotlin. **[documented]** https://detekt.dev/docs/intro

### Official recommendation and reference practice

- Lint is not part of the normal build. Google strongly recommends running it explicitly in CI. A baseline file lets you fail the build only on new issues. **[documented]** https://developer.android.com/studio/write/lint
- Kotlin's coding conventions can be applied from the IDE with "Set from... Kotlin style guide". **[documented]** https://kotlinlang.org/docs/coding-conventions.html
- Now in Android uses Spotless with ktlint (ktlint 1.4.0, Spotless 8.3.0) and Android Lint. It has no detekt. **[reference project]** https://raw.githubusercontent.com/android/nowinandroid/main/gradle/libs.versions.toml
- Its CI runs on `ubuntu-latest` with JDK 21, `actions/setup-java@v5` and `gradle/actions/setup-gradle@v4`. Steps include `spotlessCheck`, unit tests, assembling the app and lint, plus emulator tests in a second job. **[reference project]** https://raw.githubusercontent.com/android/nowinandroid/main/.github/workflows/Build.yaml
- architecture-templates `base` has a `.github/workflows` folder but no formatter config. **[reference project]** https://github.com/android/architecture-templates/tree/base

### Versions and status

- ktlint 2.0.0 is the release marked latest. **[documented]** https://github.com/pinterest/ktlint/releases
- Spotless Gradle plugin docs reference 8.12.0. **[documented]** https://github.com/diffplug/spotless/tree/main/plugin-gradle
- detekt 1.23.8 (February 2025) is the latest stable. 2.0.0-alpha.8 (11 December 2026) is a pre-release, and the docs site defaults to it. **[documented]** https://github.com/detekt/detekt/releases and https://detekt.dev/docs/intro
- Gradle's own docs use `gradle/actions/setup-gradle@v6`. It caches Gradle state and validates the Gradle wrapper. They advise against also turning on `setup-java`'s Gradle cache. **[documented]** https://github.com/gradle/actions/blob/main/docs/setup-gradle.md
- GitHub's Gradle tutorial still pins setup-gradle v4.4.2 in its template. **[documented]** https://docs.github.com/en/actions/tutorials/build-and-test-code/java-with-gradle

### Lighter option for one person

- Spotless with ktlint for formatting, Android Lint, and one GitHub Actions job: checkout, `setup-java` (JDK 17 or 21), `setup-gradle`, then `./gradlew spotlessCheck lintDebug testDebugUnitTest assembleDebug`. **[inference]** from the pages above
- Turn on "format on save" in Android Studio with the same `.editorconfig`, so CI rarely fails on style. **[inference]**

### When the heavier option pays off

- Add detekt when the code has grown enough that complexity rules (long methods, deep nesting) would catch real problems, ideally after 2.0 is stable. **[inference]**
- Add emulator tests in CI, dependency guards and screenshot tests later. Testing tools are researched separately. **[inference]**

## 9. Where newcomers from Flutter or React Native most often go wrong

Each item is the pitfall, then what the docs say instead.

1. **Keeping state in the screen host.** In React Native the JS context survives rotation. On Android the `Activity` is destroyed and recreated, and the docs call putting all code in an `Activity` "a common mistake". Keep state in ViewModels and the data layer. **[documented]** https://developer.android.com/topic/architecture
2. **Assuming the app starts at the home screen.** A widget update, an alarm or the wallpaper can start the process with no Activity. Components can launch "out of order" and be destroyed "at any time". Put shared setup in Hilt singletons or `Application`, not in `MainActivity`. **[documented]** same page; **[inference]** for the advice
3. **Copying Now in Android's module layout.** Its own write-up calls the layout a guideline, and the modularization guide warns about going "too fine-grained". **[documented]** https://developer.android.com/topic/modularization and **[reference project]** https://github.com/android/nowinandroid/blob/main/docs/ModularizationLearningJourney.md
4. **Writing a use case for every repository call** (a Clean Architecture habit). The domain layer page warns this adds "complexity for little benefit". **[documented]** https://developer.android.com/topic/architecture/domain-layer
5. **Passing the ViewModel down the tree,** like prop-drilling a store. Pass state down and lambdas up. **[documented]** https://developer.android.com/topic/architecture/ui-layer/stateholders
6. **Emitting one-off events from the ViewModel,** like an event emitter for "show snackbar". Model it as state instead. **[documented]** https://developer.android.com/topic/architecture/recommendations
7. **Holding a `Context` in a ViewModel** or using `AndroidViewModel`. Move that need to the data layer or the UI. **[documented]** same page
8. **Creating a second DataStore or database instance** in a widget or receiver. Two DataStores for one file in a process throw `IllegalStateException`. Inject the single instance. **[documented]** https://developer.android.com/topic/libraries/architecture/datastore
9. **Doing long work in a receiver,** or broadcasting to yourself as an event bus (the `DeviceEventEmitter` habit). Use `goAsync()` for a few seconds, and `Flow`s for in-app events. **[documented]** https://developer.android.com/develop/background-work/background-tasks/broadcasts
10. **Expecting alarms to survive a reboot.** They don't; reschedule on boot. **[documented]** https://developer.android.com/develop/background-work/services/alarms
11. **Following stale tutorials.** Since AGP 9 the `kotlin-android` plugin breaks the build and kapt is unsupported. `hiltViewModel()` moved to a new artifact. Navigation 2 is in maintenance mode. Check the date on any snippet. **[documented]** https://developer.android.com/build/migrate-to-built-in-kotlin, https://developer.android.com/jetpack/androidx/releases/hilt, https://developer.android.com/jetpack/androidx/releases/navigation
12. **Treating lint as part of the build.** Unlike a TypeScript compile, Android Lint does not run on a normal build. Run it in CI. **[documented]** https://developer.android.com/studio/write/lint
13. **Reading the widget's state from memory.** Widgets are rendered by another process, and in-memory state "can be destroyed at any time". Read from the repository and push updates. **[documented]** https://developer.android.com/develop/ui/compose/glance/glance-app-widget

## Recommendation

**Module layout (v1):**

```
:app                      Android application
  data/                   Room database, DAOs, DataStore, repositories, Hilt modules
  domain/                 CountdownClock: time remaining, Time's up, Time elapsed (no Android imports)
  countdownlist/          screen + ViewModel
  countdownedit/          screen + ViewModel (create, edit, mark completed, Reactivate)
  pinned/                 choosing Pinned Countdowns
  settings/               screen + ViewModel
  navigation/             NavKeys, NavDisplay, entry provider
  wallpaper/              WallpaperService + Engine (@AndroidEntryPoint)
  widget/                 GlanceAppWidget, receiver, @EntryPoint
  notifications/          AlarmScheduler, Alert and Ping receivers, boot receiver
:core:designsystem        Android library: theme, tokens, reusable composables
```

**Architecture:** UI layer and data layer. One ViewModel per screen with a single `uiState: StateFlow`. Repositories expose `Flow`s and `suspend` functions. No use-case classes except `CountdownClock`.

**DI:** Hilt with KSP. `@AndroidEntryPoint` on the activity, the wallpaper service and the receivers. A Hilt `@EntryPoint` for the Glance widget.

**Navigation:** Navigation 3 (1.2.x) with `lifecycle-viewmodel-navigation3` and `hiltViewModel()`.

**Storage:** Room as the single source of truth for Countdowns, Alerts, Pings and the Pinned Countdown order. Preferences DataStore for app settings. All components in the default process.

**Build:** Kotlin DSL, `gradle/libs.versions.toml`, AGP 9.5 with built-in Kotlin, `minSdk 28`, `targetSdk 36`, `debug` with `applicationIdSuffix ".debug"` and `release`. No flavors, no `build-logic` until a third Android module.

**Tooling:** Spotless with ktlint, Android Lint with a baseline, one GitHub Actions workflow with `setup-gradle`. detekt later.

**Starting point:** generate the project from architecture-templates `base`. It already has Hilt, Room, Navigation 3, Compose, a version catalog and a CI folder in a single module. Then add `:core:designsystem`.

### Not established by this research

- Whether Hilt's `@AndroidEntryPoint` works on a `WallpaperService` subclass in practice. The docs list `Service` generically; I found no sample that does it.
- Whether a Hilt-injected `BroadcastReceiver` must call `super.onReceive()` for injection to happen. The Hilt pages I read don't say.
- Any official Android doc showing Hilt with a Glance widget. The only pattern found is in the SociaLite sample.
- Whether current Compose and AndroidX Hilt artifacts force `compileSdk` 37.
- Google Play's target API requirement for 2027; no page I read names one yet.
- The `GlanceAppWidget` reference page itself; its `CoroutineWorker` wording was seen only in a search summary, not read on the page.
- Whether Room 3 and WorkManager's own Room 2 dependency (pulled in by Glance) cause any build or size issue in practice.
- Whether ktlint 2.0.0 works with Spotless 8.12.0, and whether detekt 1.23.8 works with AGP 9.5 and current Kotlin.
- The contents of the architecture-templates CI workflow.
- Build-time numbers for one module versus two; nothing was measured.

## Open questions

For the grilling session in #19:

1. One module or two at the start? Is a separate `:core:designsystem` module worth it from day one, and should it come with a small catalog app?
2. Room 3.0 (what the setup page now shows) or Room 2.8 (what both reference projects still use)?
3. Settings in Preferences DataStore, or in a Room table so there is only one storage technology?
4. Should `CountdownClock` live in a plain Kotlin module so it is tested without Android, or stay a package in `:app`?
5. Hilt from the start, or manual DI first? Hilt matches the docs and the entry points; manual DI has no code generation to learn.
6. Generate the project from architecture-templates `base`, or start from Android Studio's empty Compose template?
7. ktlint through Spotless (as Now in Android does) or through a dedicated ktlint Gradle plugin? detekt now or later?
8. What must CI block on for every pull request: format, lint, unit tests, a debug build? Anything more is for the testing research.
9. `compileSdk` 36 or 37, and should the app target API 37 early?
10. Should the debug build install alongside the Play build, given it would add a second live wallpaper and widget entry on the test phones?
