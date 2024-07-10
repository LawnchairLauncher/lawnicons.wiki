**Lawnicons **is an icon pack that replicates Material You's themed icons in a consistent way. This document describes basic things you should know when developing code for Lawnicons. If you want to add an icon, see [CONTRIBUTING.md](https://github.com/LawnchairLauncher/lawnicons/blob/develop/CONTRIBUTING.md#contributing-icons) for the icon guidelines.

## App architecture
Lawnicons uses [Modern Android Development](https://developer.android.com/modern-android-development) principles. These include the following libraries:

* [Jetpack Compose](https://developer.android.com/jetpack/compose) with Material 3 theme for the UI
* [Kotlin](https://developer.android.com/kotlin) with `[spotless](https://github.com/diffplug/spotless)` for formatting code
* [Dagger Hilt](https://developer.android.com/training/dependency-injection/hilt-android) for dependency injection
* [Retrofit](https://github.com/square/retrofit) for web requests

## Modules overview
Lawnicons contains two modules: `app` and `svg-processor`.

### `app` module
### `svg-processor` module