**Lawnicons** is an icon pack that replicates Android 13's themed icons in a consistent way. This document describes basic things you should know when developing code for Lawnicons. If you want to add an icon, see [CONTRIBUTING.md](https://github.com/LawnchairLauncher/lawnicons/blob/develop/CONTRIBUTING.md#contributing-icons) for the icon guidelines.

## Setup
* Download and install the [latest canary version of Android Studio and the Android SDK](https://developer.android.com/studio/preview). You may use the stable version, but some things might not function.
* Clone the git repository: `git clone https://github.com/LawnchairLauncher/lawnicons.git`
* Open the project in Android Studio

## App architecture
Lawnicons uses [Modern Android Development](https://developer.android.com/modern-android-development) principles. These include the following libraries:

* [Jetpack Compose](https://developer.android.com/jetpack/compose) with Material 3 theme for the UI
* [Kotlin](https://developer.android.com/kotlin) with `[spotless](https://github.com/diffplug/spotless)` for formatting code
* [Dagger Hilt](https://developer.android.com/training/dependency-injection/hilt-android) for dependency injection
* [Retrofit](https://github.com/square/retrofit) for HTTP requests

## Modules overview
Lawnicons contains two modules: `app` and `svg-processor`.

### `app` module
The `app` module contains most of the code relating to the app. See "[About the `app` module`](app-module)" for additional information.

### `svg-processor` module
The `svg-processor` processes the SVGs from the app. See the [processing SVGs](svg-processor-module) page for more info.