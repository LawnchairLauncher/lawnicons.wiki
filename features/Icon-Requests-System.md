Lawnicons allows users to request icons for apps that are not yet themed. This feature involves detecting unthemed apps installed on the user's device, preparing a list, and then guiding the user to submit this list, typically via a pre-filled Google Form.

## How it works: User perspective

1.  The user taps the "Request Icons" button. This button is an icon button in the bottom toolbar.
2.  If icon requests are currently disabled by the Lawnicons maintainers (a setting fetched from the Lawnicons website), a message informs the user.
3.  If requests are enabled and the user has unthemed apps:
    *   The system prepares a list of these apps.
    *   If the list is short enough, tapping the button directly opens a pre-filled Google Form in the user's browser with the app details.
    *   If the list is too long for a direct link (due to URL length limitations), the app copies the list to the clipboard and shows a message. It then provides a button or link to open the blank Google Form, where the user can paste the list.
4.  If the user has no unthemed apps installed, opening the icon request form might take them directly to the blank Google Form (as there's nothing to pre-fill).
5.  A one-time snackbar might appear on first use to explain the feature.

## Key components and their roles

*   **UI Layer (`ui/` package):**
    *   **`home/IconRequestHandler.kt`:** This is the central Composable for managing icon request interactions.
        *   It contains `IconRequestIconButton`, a button to show the icon request screen.
        *   `RequestHandler` (a core part of `IconRequestHandler.kt`) encapsulates the complex logic:
            *   Detecting clicks and long-presses on the request button.
            *   Checking if icon requests are enabled (both the global setting and the preference).
            *   Formatting the list of `IconRequest` objects.
            *   Determining if a direct pre-filled link is feasible (`DIRECT_LINK_MAX_LENGTH` in `util/Constants.kt`).
            *   Opening URLs or copying text to the clipboard.
            *   Displaying various Snackbars for feedback (first use hint, requests disabled, list too large).
    *   **`home/Home.kt`:** Passes necessary data/callbacks to `HomeBottomToolbar` which uses `IconRequestIconButton`. It also provides the `SnackbarHostState`.
*   **ViewModel Layer (`viewmodel/` package):**
    *   **`LawniconsViewModelImpl.kt`:**
        *   Exposes `iconRequestModel` (`StateFlow<IconRequestModel?>`): This contains the list of unthemed apps (`IconRequest` objects) detected by the `IconRepository`.
        *   Exposes `iconRequestsEnabled` (a `Boolean`): This reflects the setting fetched from the Lawnicons website via `IconRequestSettingsRepository`. This is the *global* enable/disable switch.
*   **Data Layer (`repository/` package):**
    *   **`IconRepositoryImpl.kt`:**
        *   In its `init` block, after fetching all Lawnicons-supported icons and the list of user-installed apps (via `util/GetSystemPackageList.kt`), it compares these two lists.
        *   It identifies installed apps that do *not* have a corresponding themed icon in Lawnicons.
        *   This list of unthemed apps is compiled into `IconRequest` objects and exposed via the `iconRequestList` `MutableStateFlow` (which becomes the `iconRequestModel` in the ViewModel).
    *   **`IconRequestSettingsRepository.kt`:**
        *   Fetches a simple JSON object from the Lawnicons website (via `IconRequestSettingsAPI`) to determine if icon requests are globally enabled (`IconRequestSettings.enabled`).
    *   **`PreferenceManager.kt` (in `repository/`):**
        *   `forceEnableIconRequest`: A debug preference to allow developers to test the request flow even if globally disabled.
        *   `showFirstLaunchSnackbar`: Tracks if the introductory snackbar for icon requests has been shown.
        *   `iconRequestsEnabled`: Stores the last fetched global status; used for quick access and by UI.
*   **Model Layer (`model/` package):**
    *   `IconRequest.kt`: Data class holding the `label` and `componentName` of an app to be requested.
    *   `IconRequestModel.kt`: Holds a list of `IconRequest` objects and the total count.
    *   `IconRequestSettings.kt`: Data class for parsing the JSON response from the website about request status.
*   **Utility (`util/` package):**
    *   `Constants.kt`: Defines `ICON_REQUEST_FORM` (the base URL for the Google Form) and `DIRECT_LINK_MAX_LENGTH`.
    *   `UrlUtils.kt`: `visitUrl()` extension function to open URLs in a browser.
    *   `Clipboard.kt`: `copyTextToClipboard()` function.
    *   `GetSystemPackageList.kt`: Provides the list of all launchable applications installed on the user's device.

## Data flow for an icon request

1.  **App Startup:** `IconRepository` determines the list of unthemed apps and updates `iconRequestModel`. `LawniconsViewModel` fetches the global `iconRequestsEnabled` status.
2.  **User Interaction:** User taps the request icon/FAB (UI).
3.  **Logic in `RequestHandler`:**
    *   Checks `lawniconsViewModel.iconRequestsEnabled` and the `forceEnableIconRequest` preference.
    *   Retrieves `lawniconsViewModel.iconRequestModel.list`.
    *   Formats the list into a string.
    *   Checks string length against `DIRECT_LINK_MAX_LENGTH`.
    *   **If direct link possible:** Constructs the URL (`Constants.ICON_REQUEST_FORM` + query parameters) and calls `context.visitUrl()`.
    *   **If list too long:** Calls `copyTextToClipboard()` and shows a snackbar, then provides `Constants.ICON_REQUEST_FORM` (blank form) for the user to open.
    *   **If no icons to request:** Opens `Constants.ICON_REQUEST_FORM` directly.
    *   **If requests disabled:** Shows a "requests suspended" snackbar.

This system aims to make icon requesting as seamless as possible for the user while handling various edge cases and constraints.