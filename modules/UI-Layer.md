The user interface (UI) for Lawnicons is built entirely with [Jetpack Compose](https://developer.android.com/jetpack/compose). This modern toolkit allows us to create a declarative and reactive UI, making it more intuitive to build and maintain.

## Key characteristics

*   **Location:** You'll find all UI-related code in the `app/src/main/java/app/lawnchair/lawnicons/ui/` directory.
*   **Organization:**
    *   `theme/`: Contains `LawniconsTheme.kt` (which sets up Material 3 Expressive, dynamic coloring, and contrast modes) and `LawniconsColor.kt` (for color palette definitions).
    *   `components/`: This package is for UI building blocks.
        *   `core/`: Generic, reusable Composables like `LawniconsScaffold.kt` and `SimpleListRow.kt`.
        *   Subpackages like `home/` or `iconpreview/` contain Composables specific to those features.
    *   `destination/`: Defines the Composable functions for each screen (for example, `Home.kt`, `About.kt`) and their navigation setup.
*   **Core Principles:**
    *   **Unidirectional Data Flow (UDF):** State (data) flows down from ViewModels to Composables. User actions (events) flow up from Composables to ViewModels.
    *   **Reactivity:** The UI updates automatically when the state it observes changes. We typically use `collectAsStateWithLifecycle` to listen to `StateFlow` from ViewModels.
*   **Navigation:**
    *   Lawnicons uses [Jetpack Compose Navigation](https://developer.android.com/jetpack/compose/navigation).
    *   Routes and arguments are type-safe, thanks to integration with [Kotlinx Serialization](https://github.com/Kotlin/kotlinx.serialization). You can see this in action in `ui/Lawnicons.kt` (for the `NavHost`) and the files within the `destination/` package.
*   **Responsiveness:**
    *   The app adapts to different screen sizes. `MainActivity.kt` calculates `isExpandedScreen` using `WindowWidthSizeClass`.
    *   Composables like `TopAppBar.kt`, the home screen's bottom toolbar/FAB, and `IconPreviewGrid.kt` adjust their layout based on this value.
*   **Previews in Android Studio:**
    *   We use the `@PreviewLawnicons` custom annotation and `SampleData` (from `ui/util/PreviewUtils.kt`) to create effective UI previews.
    *   `LocalInspectionMode.current` helps simplify previews by, for example, avoiding network requests for images.

## Important UI components

*   `MainActivity.kt`: The app's single Activity. It initializes Compose, determines screen size characteristics, and handles the `ICON_PICKER_INTENT_ACTION`.
*   `Lawnicons.kt` (in `ui/`): The root Composable containing the `NavHost` which manages navigation between different screens.
*   `LawniconsScaffold.kt`: A common scaffold structure used by most screens, providing a consistent top app bar.
*   `IconPreviewGrid.kt`: Displays the main grid of icons efficiently using `LazyVerticalGrid`.
*   `HomeTopBar.kt` and `SearchContents.kt`: These Composables manage the search interface and display search results.

The UI layer is designed to be a presentation layer. It focuses on displaying data provided by ViewModels and capturing user input, delegating business logic to the ViewModels.