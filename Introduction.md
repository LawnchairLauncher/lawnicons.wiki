Welcome to the Lawnicons developer wiki! Lawnicons is an open-source icon pack that provides a large collection of themed icons, designed to give your Android device a consistent look with Material You. This guide will help you understand our codebase and contribute effectively.

If you're interested in designing and contributing icons, please see our [icon contribution guidelines](https://github.com/LawnchairLauncher/lawnicons/blob/develop/CONTRIBUTING.md#contributing-icons).

## Get started

To begin developing for Lawnicons, you'll need the following:

*   **Android Studio:** We recommend using the latest Canary version.
*   **Git:** You'll use Git to clone the repository: `git clone https://github.com/LawnchairLauncher/lawnicons.git`.
*   **SDKs:**
    *   Java Development Kit (JDK) 21.
    *   The Android SDK versions are defined in the `app/build.gradle.kts` file. Typically, these are:
        *   `minSdk`: 26 (Android 8.0 Oreo)
        *   `compileSdk` and `targetSdk`: The latest stable Android version (for example, 36 for Android 16).

## Build the app

You can build Lawnicons using Android Studio or from the command line:

*   **Android Studio:**
    1.  Open the cloned project.
    2.  In the **Build Variants** panel, select the `appDebug` variant.
    3.  Run the `app` configuration.
*   **Command Line:**
    *   On macOS or Linux: `./gradlew app:assembleDebug`
    *   On Windows: `.\gradlew.bat app:assembleDebug`

## Development practices

To ensure your contributions align with our project standards:

*   Create your pull requests against the `develop` branch.
*   Write your code in Kotlin, following the official [Kotlin coding conventions](https://kotlinlang.org/docs/coding-conventions.html).
*   Format your code by running `./gradlew spotlessApply` before you commit your changes.

## Understand the app architecture

Lawnicons is built using [Modern Android Development (MAD)](https://developer.android.com/modern-android-development) practices. This involves several key technologies:

*   **User Interface:** [Jetpack Compose](https://developer.android.com/jetpack/compose) with [Material 3 Expressive](https://m3.material.io/blog/building-with-m3-expressive) for creating a reactive and modern UI.
*   **Programming Language:** [Kotlin](https://developer.android.com/kotlin). We use [Spotless](https://github.com/diffplug/spotless) to maintain consistent code formatting.
*   **Dependency Injection:** [Dagger Hilt](https://developer.android.com/training/dependency-injection/hilt-android) manages dependencies, which helps in creating a modular and testable application.
*   **Network Requests:** [Retrofit](https://github.com/square/retrofit) handles HTTP communication with external APIs.
*   **Asynchronous Programming:** Kotlin [Coroutines and Flow](https://developer.android.com/kotlin/coroutines) are used for managing background tasks and handling streams of data.

## Explore the modules

The Lawnicons project is organized into two main Gradle modules:

*   **`app` module:** This module contains the code for the user-facing Android application. Learn more in [About the `app` module](About-the-app-module).
*   **`svg-processor` module:** This is a build-time utility. It processes SVG files into Android Vector Drawables and generates necessary configuration files for the icon pack. Discover more in [About the `svg-processor` module](About-the-svg‐processor-module).