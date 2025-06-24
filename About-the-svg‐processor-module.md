The `svg-processor` module is a Kotlin command-line utility that plays a vital role in Lawnicons' build process. It automates the transformation of source SVG icons into Android Vector Drawables and generates essential configuration files for the icon pack.

## What it does

The `svg-processor` performs these main functions:

1.  **Converts SVGs to Vector Drawables:**
    *   It takes `.svg` files from the source directory.
    *   Using the `Svg2Vector` tool (from Android SDK tools), it converts them into Android's Vector Drawable XML format.
    *   It standardizes these drawables by:
        *   Setting fill and stroke colors to a themeable color (`@color/primaryForeground`).
        *   Structuring them as [adaptive icons](https://developer.android.com/develop/ui/views/launch/icon_design_adaptive), creating a `*_foreground.xml` file and a main XML file that defines the `<adaptive-icon>` tag with appropriate background and monochrome layers.
    *   This logic is primarily in `SvgFilesProcessor.kt`.
2.  **Generates Icon Pack Configuration Files:**
    *   `res/xml/drawable.xml`: An index of all drawable resources, which some launchers use for icon browsing.
    *   `res/xml/grayscale_icon_map.xml`: A mapping used as a fallback for themed icons, particularly for older versions of Lawnchair or other compatible launchers.
    *   It also copies the master `app/assets/appfilter.xml` (which defines app-to-icon mappings) to `res/xml/appfilter.xml` so the app can use it at runtime.
    *   This is handled by `ConfigProcessor.kt`.
3.  **Creates a "New Icons" Diff File:**
    *   It compares the current `appfilter.xml` with the version from the previous official Git release tag (or a specified custom tag).
    *   The differences (newly added icons) are written to `res/xml/appfilter_diff.xml`. The app uses this file to power its "New Icons" screen.
    *   This functionality resides in `AppfilterDiffCreator.kt`.

## How it runs

*   The main entry point for the processor is `Main.kt` within this module.
*   It's designed to be run during the Gradle build. The configuration in `svg-processor/build.gradle.kts` ensures it runs automatically if source SVG files or the `app/assets/appfilter.xml` file have changed.
*   You can also run it manually from the command line: `./gradlew svg-processor:run`.

For more detailed information on its internal workings, see [SVG Processor Internals](SVG-Processor-Internals).