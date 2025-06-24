This page lists common issues you might encounter while developing Lawnicons, along with potential solutions.

## Build issues

*   **Long Initial Sync/Build Times:**
    *   **Symptom:** The first time you open the project or after a major Gradle change, Android Studio might take a long time (10-30 minutes or more on some machines) to sync and build.
    *   **Reason:** Gradle needs to download dependencies, configure the project, and perform initial compilation.
    *   **Solution:** This is often normal. Ensure Android Studio has sufficient RAM allocated. Subsequent builds are usually much faster due to caching. If it's consistently slow, check your internet connection or consider investigating Gradle build performance.
*   **Hilt Compilation Errors:**
    *   **Symptom:** Errors related to dependency injection, often mentioning missing bindings or Hilt components.
    *   **Common Causes:**
        *   Missing `@AndroidEntryPoint` on an `Activity` or `Fragment` (though Lawnicons uses a single Activity).
        *   Missing `@HiltViewModel` on a ViewModel class.
        *   An injected dependency (like a Repository) doesn't have an `@Inject constructor` or isn't provided by a Hilt module.
        *   Incorrect scoping of dependencies or modules.
    *   **Solution:** Carefully review Hilt annotations. Ensure all constructor-injected classes are known to Hilt or provided by a module in the `di/` or `api/` packages. Consult the [Hilt documentation](https://developer.android.com/training/dependency-injection/hilt-android).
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
*   **Network-Related Features Not Working (Contributors, Icon Request Settings):**
    *   **Symptom:** The contributors list is empty, or icon request functionality seems disabled unexpectedly.
    *   **Troubleshooting:**
        *   Ensure your device/emulator has an active internet connection.
        *   Check Android Studio's Logcat for network error messages from Retrofit or OkHttp.
        *   The GitHub API might be rate-limiting requests if you've made many recently.
        *   The Lawnicons website hosting the settings JSON might be temporarily down.

## General tips

*   **Clean Build:** Run `./gradlew clean` and then rebuild the project if you encounter strange or inconsistent behavior.
*   **Invalidate Caches / Restart:** In Android Studio, **File > Invalidate Caches / Restart...** can sometimes resolve persistent IDE or build issues.
*   **Check Logcat:** Android Studio's Logcat panel is invaluable for seeing error messages and debug output from the app at runtime.
*   **Search GitHub Issues:** Before reporting a new bug, search the [LawnchairLauncher/lawnicons issues](https://github.com/LawnchairLauncher/lawnicons/issues) to see if it has already been reported.

If you encounter an issue not listed here, or if the suggested solutions don't help, please consider [creating a new issue](https://github.com/LawnchairLauncher/lawnicons/issues/new/choose) with detailed steps to reproduce the problem.