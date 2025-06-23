The [`app` module](https://github.com/LawnchairLauncher/lawnicons/tree/develop/app) contains most of the code relating to the Lawnicons core app.

## High level overview
- `app.lawnchair.lawnicons`:
  - `MainActivity.kt`: contains activity code and in-app icon picker code
  - `LawniconsApplication.kt`: application class Hilt uses to provide dependencies
- `api` package: contains module definitions to interact with public website APIs; used by Hilt to provide the data sources for each repository
- `di` package: contains module definitions used by Hilt to provide the repositories for each ViewModel
- `model` package: contains serializable data classes used by the Lawnicons app
- `repository` package: contains repositories used by the `viewmodel` package, based from local or API data
- `ui` package: contains UI code made with Jetpack Compose
- `util` package: contains utilities used by the `repository` package
- `viewmodel` package: contains ViewModels used by the `ui` package, based from data from each repository