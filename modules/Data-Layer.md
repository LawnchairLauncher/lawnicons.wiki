The Data layer in Lawnicons is responsible for providing and managing all the data the application needs. It abstracts the underlying data sources from the rest of the app, particularly from the ViewModels. This separation makes the app more modular, easier to test, and flexible to changes in how data is stored or fetched.

The primary components of the Data layer are **Repositories**, found in the `repository/` package.

## Role of Repositories

Repositories act as a single source of truth for specific types_of data. For example, `IconRepository` handles all data related to app icons, while `GitHubContributorsRepository` manages fetching contributor information.

Key responsibilities of Repositories include:

*   **Data Abstraction:** They hide the details of where data comes from (for example, a local XML file, a remote API, or SharedPreferences) and how it's fetched or stored.
*   **Data Fetching & Caching:** Repositories retrieve data from various sources and may implement simple caching strategies (often implicitly by exposing data via `StateFlow` which holds the latest value).
*   **Data Transformation:** They can transform raw data from sources into a more usable format for the ViewModels and the UI.
*   **Providing a Clean API:** Repositories offer a clear and concise API (usually functions that return Kotlin `Flow`s) for ViewModels to request data.
*   **Using Coroutines:** Data operations, especially I/O-bound ones like network requests or file access, are typically performed on background threads using Kotlin Coroutines (often on `Dispatchers.IO` or `Dispatchers.Default`).

## Data Sources Used in Lawnicons

Lawnicons utilizes several types of data sources:

1.  **Local XML Files:**
    *   `appfilter.xml` (master icon mappings), `drawable.xml` (icon index), `grayscale_icon_map.xml` (fallback themed icons), and `appfilter_diff.xml` (new icons).
    *   These are primarily located in `app/src/main/res/xml/` (copied/generated there by the `svg-processor` module) or `app/assets/` (for the source `appfilter.xml`).
    *   The `IconRepository` (via `util/GetIconInfo.kt`) parses these XML files to build the `IconInfoModel`.
2.  **Local Assets (JSON):**
    *   The `OssLibraryRepository` reads JSON files bundled in the app's `assets/` directory (specifically `app/cash/licensee/artifacts.json`) to provide information about open-source licenses.
3.  **SharedPreferences (via `PreferenceManager`):**
    *   Used for storing simple app settings and user preferences.
    *   Accessed through `PreferenceManager.kt` located in the `repository/` package.
4.  **Remote APIs (via Retrofit):**
    *   **GitHub API:** Used by `GitHubContributorsRepository` to fetch the list of project contributors. The Retrofit interface is `GitHubContributorsAPI` in the `api/` package.
    *   **Lawnicons Website API:** Used by `IconRequestSettingsRepository` to fetch global settings, like whether icon requests are enabled. The Retrofit interface is `IconRequestSettingsAPI` in the `api/` package.

## `PreferenceManager.kt` - Managing App Settings

Lawnicons uses SharedPreferences to store user settings and internal app state. To make this easier to work with in a reactive way with Jetpack Compose, we have a custom `PreferenceManager` class.

*   **Why a Custom Wrapper?**
    *   **Reactivity for Compose:** Standard SharedPreferences are not directly observable in a way that Compose UI can easily react to changes. `PreferenceManager` uses helper classes like `BoolPref` and `IntPref` which expose preference values as a `State<T>` (using `produceState`). This means when a preference changes, any Composable observing that state will automatically recompose.
    *   **Type Safety & Convenience:** Provides type-safe accessors (`get()`, `set()`, `toggle()`) and centralizes preference keys.
    *   **Testability:** `PreferenceManager` can be instantiated with a `DummySharedPreferences` implementation, making it easy to mock preferences for UI Previews or tests.
*   **How it Works:**
    *   `PreferenceManager` is a singleton, typically accessed via `preferenceManager()` composable function in the UI or injected into Repositories/ViewModels if needed elsewhere.
    *   It defines inner classes like `BoolPref("key", defaultValue)` which handle the actual reading and writing to SharedPreferences.
    *   The `asState()` composable function within these preference classes registers a `SharedPreferences.OnSharedPreferenceChangeListener` to update the Compose `State` when the underlying preference value changes.
*   **Example Preferences:**
    *   `showDebugMenu`: Controls visibility of the debug menu.
    *   `currentLawniconsVersion`: Tracks the app version to help with features like showing "New Icons" after an update.

## Data Models (`model/` package)

The `model/` package contains Kotlin `data class`es that define the structure of the data used in the app. Examples include:

*   `IconInfo`: Represents an individual icon, its drawable name, and associated app components.
*   `IconInfoModel`: A wrapper holding a list of `IconInfo` objects and a total count.
*   `GitHubContributor`: Represents a contributor fetched from the GitHub API.
*   `OssLibrary`: Represents an open-source library and its license information.

Many of these models are `@Serializable` to work with [Kotlinx Serialization](https://github.com/Kotlin/kotlinx.serialization) for parsing JSON from APIs or for passing data as type-safe navigation arguments.

The Data layer, through its Repositories and models, ensures that ViewModels have access to well-structured, up-to-date information without needing to know the complexities of data storage or retrieval.