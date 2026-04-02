This page lists common issues you might encounter while developing Lawnicons, along with potential solutions.

## Build issues

*   **Long Initial Sync/Build Times:**
    *   **Symptom:** The first time you open the project or after a major Gradle change, Android Studio might take a long time (10-30 minutes or more on some machines) to sync and build.
    *   **Reason:** Gradle needs to download dependencies, configure the project, and perform initial compilation.
    *   **Solution:** This is often normal. Ensure Android Studio has sufficient RAM allocated. Subsequent builds are usually much faster due to caching. If it's consistently slow, check your internet connection or consider investigating Gradle build performance.
*   **Metro Compilation Errors:**
    *   **Symptom:** Errors related to dependency injection, often mentioning missing bindings, unresolved providers, or issues with `LawniconsGraph`.
    *   **Common Causes:**
        *   A repository implementation is missing `@ContributesBinding(LawniconsScope::class)`, so Metro cannot bind the implementation to its interface.
        *   A ViewModel class is missing the `@ViewModelKey` and `@ContributesIntoMap(LawniconsScope::class)` annotations, so it is not registered in the ViewModel map.
        *   A `@Provides` function in a module interface is missing the `@ContributesTo(LawniconsScope::class)` annotation on the enclosing interface.
        *   A dependency is not scoped correctly with `@SingleIn(LawniconsScope::class)` when it should be a singleton.
        *   A constructor parameter cannot be resolved because the type has no `@ContributesBinding`, no `@Provides` function, and no direct constructor available to Metro.
    *   **Solution:** Carefully review Metro annotations. Ensure all repository implementations use `@ContributesBinding`, all ViewModels use `@ViewModelKey` + `@ContributesIntoMap`, and all module interfaces use `@ContributesTo`. Consult the [Metro documentation](https://zacsweers.github.io/metro/latest/).
*   **`svg-processor` Task Failures:**
    *   **Symptom:** Errors during the `./gradlew svg-processor:run` task or when the `preBuild` task (which depends on it) runs.
    *   **Common Causes:**
        *   Invalid SVG files in the `svgs/` directory that `Svg2Vector` cannot process.
        *   Issues with Git commands (for example, if `git` is not in your system PATH, or if tags are missing when `AppfilterDiffCreator` tries to find a previous release).
        *   File permission issues in the output directories (`app/src/runtime/res/`).
    *   **Solution:** Check the console output from the `svg-processor` task for specific error messages. Validate problematic SVGs. Ensure Git is correctly installed and accessible. Check file permissions.

## Runtime issues

*   **Icons Not Displaying Correctly or Missing:**
    *   **Symptom:** Some icons don't appear in the app, or they don't look as expected.
    *   **Troubleshooting:**
        *   Verify the SVG file in the `svgs/` directory.
        *   Ensure the icon is correctly mapped in `app/assets/appfilter.xml`.
        *   Clean and rebuild the project to force the `svg-processor` to run.
        *   Check the output in `app/src/runtime/res/drawable/` and `app/src/runtime/res/xml/` to see if the processed files were generated correctly.
*   **Network-Related Features Not Working (Contributors, Announcements, Icon Request Settings):**
    *   **Symptom:** The contributors list is empty, announcements don't appear, or icon request functionality seems disabled unexpectedly.
    *   **Troubleshooting:**
        *   Ensure your device/emulator has an active internet connection.
        *   Check Android Studio's Logcat for network error messages from Retrofit or OkHttp.
        *   The GitHub API might be rate-limiting requests if you've made many recently.
        *   The Lawnicons website hosting the settings JSON or announcements might be temporarily down.

## General tips

*   **Clean Build:** Run `./gradlew clean` and then rebuild the project if you encounter strange or inconsistent behavior.
*   **Invalidate Caches / Restart:** In Android Studio, **File > Invalidate Caches / Restart...** can sometimes resolve persistent IDE or build issues.
*   **Check Logcat:** Android Studio's Logcat panel is invaluable for seeing error messages and debug output from the app at runtime.
*   **Search GitHub Issues:** Before reporting a new bug, search the [LawnchairLauncher/lawnicons issues](https://github.com/LawnchairLauncher/lawnicons/issues) to see if it has already been reported.

If you encounter an issue not listed here, or if the suggested solutions don't help, please consider [creating a new issue](https://github.com/LawnchairLauncher/lawnicons/issues/new/choose) with detailed steps to reproduce the problem.
