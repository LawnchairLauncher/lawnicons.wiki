In Lawnicons, the ViewModel layer serves as a crucial link between the User Interface (UI), built with Jetpack Compose, and the Data layer, which consists of Repositories. ViewModels are responsible for preparing and managing UI-specific state and executing business logic based on user interactions. You'll find them in the `viewmodel/` package.

## Core responsibilities

*   **Manage UI State:**
    *   ViewModels hold data that the UI needs to display (for example, a list of icons, current search query, loading indicators).
    *   They expose this state to Composables using `kotlinx.coroutines.flow.StateFlow`. The UI then observes these flows using `collectAsStateWithLifecycle` to react to changes.
*   **Handle Business Logic:**
    *   When a user interacts with the UI (for example, types in a search bar or taps a button), the event is passed to the ViewModel.
    *   The ViewModel processes these events, which might involve calculations, data validation, or fetching data from a Repository.
*   **Lifecycle Awareness:**
    *   ViewModels use `viewModelScope` (from AndroidX Lifecycle) to launch [coroutines](https://developer.android.com/kotlin/coroutines). This ensures that any asynchronous operations are automatically cancelled if the ViewModel is cleared (for example, when the screen is destroyed), preventing memory leaks and unnecessary work.
*   **Dependency Injection:**
    *   ViewModels are typically annotated with `@HiltViewModel`. This allows [Dagger Hilt](https://developer.android.com/training/dependency-injection/hilt-android) to automatically provide them with their necessary dependencies, which are usually Repository instances.

## Examples in Lawnicons

*   **`LawniconsViewModel` (and its implementation `LawniconsViewModelImpl`):**
    *   Manages the state for the main home screen. This includes the complete list of icons (`iconInfoModel`), filtered search results (`searchedIconInfoModel`), data for icon requests (`iconRequestModel`), and information about newly added icons (`newIconsInfoModel`).
    *   It processes search queries by calling methods on the `IconRepository`.
    *   It also fetches global settings, such as whether icon requests are enabled, from the `IconRequestSettingsRepository`.
*   **`ContributorsViewModel`:**
    *   Responsible for fetching the list of GitHub contributors from the `GitHubContributorsRepository`.
    *   It exposes the data to the UI using a `ContributorsUiState` class, which can represent `Success` (with data), `Loading`, or `Error` states. This allows the UI to display appropriate feedback to the user.
*   **`AcknowledgementViewModel`:**
    *   Provides details about open-source libraries used in the app, including their license URLs, by interacting with the `OssLibraryRepository`.
*   **`NewIconsViewModel`:**
    *   Supplies the list of newly added icons to the "New Icons" screen, sourcing this data from the `NewIconsRepository`.

## Benefits for development

*   **Separation of Concerns:** ViewModels keep complex logic out of the UI code, making Composables simpler and more focused on presentation.
*   **Testability:** Because ViewModels don't have direct dependencies on the Android framework UI components (they interact with Repositories and expose state), they are easier to unit test. The use of interfaces (like `LawniconsViewModel`) and dummy implementations (`DummyLawniconsViewModel`) further aids in creating testable UI previews and unit tests.
*   **Configuration Change Resilience:** ViewModel instances survive configuration changes (like screen rotation), so UI state is preserved automatically.