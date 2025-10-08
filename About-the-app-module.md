The `app` module is the heart of the Lawnicons Android application. It's where you'll find the code for the user interface, application logic, and data management. We've structured this module using [Modern Android Development (MAD)](https://developer.android.com/modern-android-development) principles to promote clarity and maintainability.

## Architectural layers

The `app` module primarily follows an architecture similar to Model-View-ViewModel (MVVM). This pattern separates concerns into distinct layers:

```mermaid
flowchart LR
  UI["UI Layer<br/>(Jetpack Compose:<br/>Screens & Components)"]
  VM["ViewModel Layer<br/>(Business Logic & UI State)"]
  REPO["Data Layer<br/>(Repositories & Data Abstraction)"]
  DATA["Data Sources<br/>(Local XML/Assets/Prefs,<br/>Remote APIs via Retrofit)"]

  DATA --> REPO
  REPO --> VM
  VM --> UI
```

*   **UI Layer:** Built with Jetpack Compose. This layer is responsible for displaying data to the user and capturing user input. For more details, see [UI Layer (Compose)](UI-Layer).
*   **ViewModel Layer:** Manages UI-related state and contains the business logic. ViewModels react to user events and interact with Repositories to fetch or update data. Dive deeper in [ViewModel & State Management](ViewModel-Layer).
*   **Data Layer (Repositories):** This layer abstracts the underlying data sources (like local files, SharedPreferences, or remote APIs). Repositories provide a clean API for ViewModels to access data, often using Kotlin Flow for reactive updates. Explore this in [Data Layer & Repositories](Data-Layer).
*   **Dependency Injection:** We use Hilt to manage dependencies between these layers, making the code more modular and easier to test. Learn more at [Dependency Injection (Hilt)](Dependency-Injection).

## Key packages and their roles

> [!WARNING]
> Some parts of this documentation may be out of date.

Here's a breakdown of the main packages within the `app` module and what they do:

*   **`app.lawnchair.lawnicons` (Root Package)**
    *   `MainActivity.kt`: The app's single entry point (Activity). It sets up Jetpack Compose and handles intents like `ICON_PICKER_INTENT_ACTION`.
    *   `LawniconsApplication.kt`: The custom `Application` class, essential for initializing Hilt.
*   **`api/`**
    *   Contains [Retrofit](https://square.github.io/retrofit/) interfaces (for example, `GitHubContributorsAPI`) that define how the app communicates with external web services.
    *   Includes Hilt modules (for example, `GithubApiModule`) that provide configured instances of these API services.
*   **`di/`**
    *   Houses Hilt modules (for example, `IconRepositoryModule`) that tell Hilt how to create and provide dependencies, such as Repository instances needed by ViewModels.
*   **`model/`**
    *   Defines Kotlin `data class`es (for example, `IconInfo`, `GitHubContributor`). These classes represent the data structures used throughout the app. Many are marked `@Serializable` for use with Kotlinx Serialization.
*   **`repository/`**
    *   Contains concrete implementations of the Repository pattern. This is where you'll also find `PreferenceManager.kt` for managing SharedPreferences.
*   **`ui/`**
    *   Holds all Jetpack Compose UI code.
    *   `theme/`: Defines the app's visual appearance, including `LawniconsTheme.kt` (which supports Material 3, dynamic colors, and contrast modes) and `LawniconsColor.kt`.
    *   `components/`: Contains reusable UI elements. `core/` has generic components, while other subpackages (like `home/`) have feature-specific ones.
    *   `destination/`: Defines the Composable functions for each screen and their navigation setup.
*   **`util/`**
    *   A collection of helper functions and extension methods. You'll find utilities for tasks like parsing XML (`GetIconInfo.kt`), handling URLs (`UrlUtils.kt`), and setting up Compose Previews (`PreviewUtils.kt`).
*   **`viewmodel/`**
    *   Contains ViewModel classes (for example, `LawniconsViewModel`). These manage UI state and execute business logic.