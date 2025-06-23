**Lawnicons** is an icon pack that replicates Android 13's themed icons in a consistent way. This document describes basic things you should know when developing code for Lawnicons.

If you wish to add an icon, see [CONTRIBUTING.md](https://github.com/LawnchairLauncher/lawnicons/blob/develop/CONTRIBUTING.md#contributing-icons) for the icon guidelines.

## Setup
* Download and install the [latest canary version of Android Studio and the Android SDK](https://developer.android.com/studio/preview). You may use the stable version, but some things might not function.
* Clone the git repository: `git clone https://github.com/LawnchairLauncher/lawnicons.git`
* Open the project in Android Studio

## Building Lawnicons
To build Lawnicons in Android Studio, select the `appDebug` variant and run the app.

To build Lawnicons via the command line, run the following command:

On Windows:
```sh
.\gradlew.bat app:assembleDebug
```

On Mac/Linux:
```sh
./gradlew app:assembleDebug
```

## Development tips
* Set `develop` as the base branch for pull requests.
* Use Kotlin for the programming language.
* Make sure your code is logical and well formatted. See "[Coding conventions](https://kotlinlang.org/docs/coding-conventions.html)" in the Kotlin documentation for more information.

## App architecture
Lawnicons uses [Modern Android Development](https://developer.android.com/modern-android-development) principles. These include the following libraries:

* [Jetpack Compose](https://developer.android.com/jetpack/compose) with [Material 3 Expressive](https://m3.material.io/blog/building-with-m3-expressive) for the UI,
* [Kotlin](https://developer.android.com/kotlin) with [`spotless`](https://github.com/diffplug/spotless) for formatting code,
* [Dagger Hilt](https://developer.android.com/training/dependency-injection/hilt-android) for dependency injection, and
* [Retrofit](https://github.com/square/retrofit) for HTTP requests.

## Modules overview
Lawnicons contains two modules: `app` and `svg-processor`.

### `app` module
The `app` module contains most of the code relating to the app. See "[About the `app` module](About-the-app-module)" for additional information.

### `svg-processor` module
The `svg-processor` processes the SVGs from the app into Android vector drawables. See the "[About the `svg-processor` module](About-the-svg‐processor-module)" page for more info.