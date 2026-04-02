# Introduction

## Get started

1. Clone the repository.
    ```bash
    git clone https://github.com/LawnchairLauncher/lawnicons.git
    ```
2. Open the project in Android Studio.
3. Run the `app` configuration.

## Development practices

To ensure your contributions align with our project standards:

* Create your pull requests against the `develop` branch.
* All code must be in Kotlin, following the official [Kotlin coding conventions](https://kotlinlang.org/docs/coding-conventions.html).
* Format your code using `./gradlew spotlessApply` before commiting your changes.

## App architecture

Lawnicons is built using [Modern Android Development (MAD)](https://developer.android.com/modern-android-development) practices. In particular, we use:

* [Jetpack Compose](https://developer.android.com/jetpack/compose) with [Material 3 Expressive](https://m3.material.io/blog/building-with-m3-expressive)
* [Kotlin](https://developer.android.com/kotlin) with [Spotless](https://github.com/diffplug/spotless) for formatting
* [Metro](https://zacsweers.github.io/metro/latest/) as the primary dependency injection framework
* [Retrofit](https://github.com/square/retrofit) for network requests

## Primary modules

The project is organized into two main Gradle modules: the `app` module and the `svg-processor` module.

* The [`app` module](About-the-app-module) contains the code for the main Android app.
* The [`svg-processor` module](About-the-svg‐processor-module) is a compile-time script that handles SVG to Android vector drawable conversion and other necessary configuration files.
