Lawnicons uses [Metro](https://zacsweers.github.io/metro/latest/) for dependency injection (DI). Metro is a compile-time DI framework by Zac Sweers that generates all wiring at build time. It helps us write more modular, testable, and maintainable code by managing how objects (dependencies) are created and provided.

## Why Metro?

*   **Compile-Time Safety:** All dependency resolution happens at compile time — missing or misconfigured bindings are caught before the app runs.
*   **Extension Model:** Metro's `@ContributesTo`, `@ContributesBinding`, and `@ContributesIntoMap` annotations allow modules and bindings to be automatically discovered and installed into the graph without manual wiring.
*   **Scoping:** `@SingleIn(LawniconsScope::class)` ensures singletons are created once and shared across the application.
*   **Testability:** Dependencies can be swapped for test doubles by providing alternative bindings in a test graph.

## Key Metro concepts and annotations in Lawnicons

You'll encounter these Metro annotations throughout the codebase:

*   **`@DependencyGraph`**:
    *   Applied to `LawniconsGraph.kt`.
    *   Declares the root dependency graph for the application, scoped to `LawniconsScope::class`.
    *   `LawniconsGraph` implements `ViewModelGraph` and exposes `MetroViewModelFactoryImpl`.
    *   It has a `@DependencyGraph.Factory` nested interface used by `LawniconsApplication` to create the graph with an `Application` instance.
*   **`@ContributesTo`**:
    *   Applied to module interfaces (for example, `GithubApiModule`, `WebsiteApiModule`).
    *   Tells Metro to install the module's `@Provides` functions into the `LawniconsScope` graph automatically.
*   **`@Provides`**:
    *   Used inside `@ContributesTo` module interfaces on functions.
    *   These functions tell Metro how to create and provide instances of types that cannot be constructor-injected (for example, Retrofit services, `OkHttpClient`).
    *   Example: A function in `GithubApiModule` annotated with `@Provides` creates and returns a `GitHubContributorsAPI` Retrofit service instance.
*   **`@ContributesBinding`**:
    *   Applied to implementation classes (for example, `IconRepositoryImpl`, `NewIconsRepositoryImpl`, `OssLibraryRepositoryImpl`).
    *   Automatically generates a binding from the implementation to its interface within the specified scope, eliminating the need for separate module classes with `@Binds` functions.
    *   Example: `@ContributesBinding(LawniconsScope::class)` on `IconRepositoryImpl` binds it to the `IconRepository` interface.
*   **`@ContributesIntoMap` + `@ViewModelKey`**:
    *   Applied to ViewModel classes (for example, `HomeViewModelImpl`, `ContributorsViewModel`, `NewIconsViewModel`).
    *   `@ViewModelKey` marks the class as a ViewModel entry, and `@ContributesIntoMap(LawniconsScope::class)` adds it to the ViewModel provider map that `MetroViewModelFactory` uses to create ViewModels.
    *   Example: `HomeViewModelImpl` is annotated with both, plus `binding = binding<ViewModel>()` to specify the map's value type.
*   **`@SingleIn`**:
    *   A scoping annotation. `@SingleIn(LawniconsScope::class)` ensures the annotated class is instantiated only once within the graph and reused for all subsequent injections.
    *   Applied to repository implementations (like `IconRepositoryImpl`) and module-provided singletons (like Retrofit services).
*   **`LawniconsScope`**:
    *   An abstract class (`abstract class LawniconsScope private constructor()`) that serves as the scope marker for the entire DI graph. All Metro annotations in the project reference this scope.

## How dependencies flow

1.  **Application Startup:** `LawniconsApplication.onCreate()` lazily creates the `LawniconsGraph` using `createGraphFactory<LawniconsGraph.Factory>().create(this)`.
2.  **Activity Setup:** `MainActivity` retrieves `metroVmf` (the `MetroViewModelFactoryImpl`) from `LawniconsGraph` and passes it into the Compose tree.
3.  **Composition Local:** The root `Lawnicons` Composable provides the factory via `LocalMetroViewModelFactory provides metroVmf`, making it available to all child Composables.
4.  **ViewModel Creation:** When a destination Composable needs a ViewModel, the `MetroViewModelFactory` looks up the requested ViewModel class in its `viewModelProviders` map (auto-populated by `@ContributesIntoMap`) and creates or retrieves the instance.
5.  **ViewModel Dependencies:** When Metro creates a ViewModel (for example, `HomeViewModelImpl`), it automatically resolves constructor parameters like `IconRepository`, `NewIconsRepository`, etc.
6.  **Repository Resolution:** Metro finds repository implementations via `@ContributesBinding` (for example, `IconRepositoryImpl` → `IconRepository`) and creates them with their own dependencies (like `Application`).
7.  **API Service Provision:** If a repository needs a Retrofit service (for example, `GitHubContributorsRepository` needs `GitHubContributorsAPI`), Metro resolves it from the `@Provides` function in the appropriate module (for example, `GithubApiModule`).

This system allows classes to simply declare their dependencies in their constructors, and Metro takes care of constructing and providing those dependencies at compile time.

You can explore the modules in the `di/` package and the `@ContributesBinding` annotations on repository implementations in `data/repository/` to see specific examples of how dependencies are wired.
