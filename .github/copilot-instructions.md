# Copilot Instructions – Android Layered Architecture Template

## Project overview

This repository is a drop-in starter template that demonstrates how to structure an
Android application using a strict **three-layer Clean Architecture**:

```
app/
└── src/
    └── main/
        └── java/<package>/
            ├── presentation/   ← UI layer (Jetpack Compose / ViewModel)
            ├── domain/         ← Business logic (use cases, repository interfaces)
            └── data/           ← Data sources (Room, Retrofit, DataStore, …)
```

Dependencies only point **inward**: `presentation` → `domain` ← `data`.
Neither `data` nor `presentation` may depend on each other.

---

## Layer conventions

### Presentation layer (`presentation/`)

- **UI framework**: Jetpack Compose (`@Composable` functions).
- **State holder**: `ViewModel` (from `androidx.lifecycle`).
- **UI state**: a single `data class` named `<Feature>UiState`, exposed as
  `StateFlow<T>` from the ViewModel.
- **Events**: one-shot actions are sent through a `Channel` / `SharedFlow`
  named `<Feature>Event`.
- **Navigation**: Jetpack Navigation Compose (`NavHost`, typed routes).
- **Screens** live in `presentation/<feature>/` and are named `<Feature>Screen.kt`.
- **ViewModels** live next to the screen and are named `<Feature>ViewModel.kt`.

```kotlin
// Example ViewModel skeleton
@HiltViewModel
class LoginViewModel @Inject constructor(
    private val loginUseCase: LoginUseCase,
) : ViewModel() {

    private val _uiState = MutableStateFlow(LoginUiState())
    val uiState: StateFlow<LoginUiState> = _uiState.asStateFlow()

    fun onLoginClicked(email: String, password: String) {
        viewModelScope.launch {
            _uiState.update { it.copy(isLoading = true) }
            loginUseCase(email, password)
                .onSuccess { _uiState.update { s -> s.copy(isLoading = false, isLoggedIn = true) } }
                .onFailure { e -> _uiState.update { s -> s.copy(isLoading = false, error = e.message) } }
        }
    }
}
```

### Domain layer (`domain/`)

- Contains **only pure Kotlin** – no Android imports whatsoever.
- **Repository interfaces** declare what data operations are available.
- **Use cases** are single-responsibility classes with an `operator fun invoke(…)`
  that returns `Result<T>` (stdlib) or a `Flow<T>`.
- **Models** are plain `data class`es – no ORM annotations, no serialisation
  annotations.

```kotlin
// Repository interface (domain)
interface AuthRepository {
    suspend fun login(email: String, password: String): Result<User>
}

// Use case (domain)
class LoginUseCase @Inject constructor(
    private val repository: AuthRepository,
) {
    suspend operator fun invoke(email: String, password: String): Result<User> =
        repository.login(email, password)
}
```

### Data layer (`data/`)

- Implements repository interfaces declared in `domain/`.
- **Remote**: Retrofit services + response DTOs in `data/remote/`.
- **Local**: Room DAOs + entities in `data/local/`.
- **Mappers** (`data/mapper/`) convert DTOs / entities ↔ domain models.
- Repository implementations are named `<Name>RepositoryImpl` and live in
  `data/repository/`.

```kotlin
// Repository implementation (data)
class AuthRepositoryImpl @Inject constructor(
    private val api: AuthApi,
    private val mapper: UserMapper,
) : AuthRepository {

    override suspend fun login(email: String, password: String): Result<User> =
        runCatching { mapper.toDomain(api.login(LoginRequest(email, password))) }
}
```

---

## Dependency injection

- Use **Hilt** (`com.google.dagger:hilt-android`).
- One `@Module` per layer, installed in the appropriate `@InstallIn` component:
  - Domain use cases → `SingletonComponent` (if stateless) or `ViewModelComponent`.
  - Data bindings (`AuthRepository` → `AuthRepositoryImpl`) → `SingletonComponent`.
- Annotate application class with `@HiltAndroidApp`.
- Annotate Activities / Fragments with `@AndroidEntryPoint`.
- Annotate ViewModels with `@HiltViewModel`.

---

## Asynchronous programming

- Use **Kotlin Coroutines** and **Flow** throughout.
- `suspend` functions for one-shot operations.
- `Flow<T>` for streams of data (e.g. real-time database queries).
- Always use structured concurrency – launch from `viewModelScope` or
  inject a `CoroutineDispatcher` for testability.
- **Never** use `GlobalScope`.

---

## Testing conventions

| Layer        | Framework                            | Location                        |
|--------------|--------------------------------------|---------------------------------|
| ViewModel    | JUnit 5, Turbine, MockK, Coroutines  | `test/presentation/`            |
| Use cases    | JUnit 5, MockK                       | `test/domain/`                  |
| Repository   | JUnit 5, MockK / Robolectric         | `test/data/`                    |
| UI (compose) | Compose UI Test, Hilt Testing        | `androidTest/presentation/`     |

- Name test classes `<SubjectUnderTest>Test`.
- Name test functions using backtick strings: `` `given X when Y then Z`() ``.
- Use `@TestCoroutineExtension` (or `UnconfinedTestDispatcher`) to control
  coroutine execution in unit tests.

---

## Code style

- **Language**: Kotlin only (no Java source files in new code).
- **Formatting**: follow [ktlint](https://pinterest.github.io/ktlint/) defaults
  (enforced via the Gradle plugin).
- **Null safety**: prefer `?` + safe-call (`?.`) over `!!`. Never suppress nullability warnings without a comment explaining why.
- **Immutability**: prefer `val` over `var`; use immutable collections
  (`listOf`, `mapOf`) unless mutation is strictly required.
- Package names: `com.<organisation>.<app>.<layer>.<feature>`.

---

## Build configuration

- **Min SDK**: 26  |  **Target / Compile SDK**: 35
- **AGP**: 8.x
- **Kotlin**: 2.x
- Version catalogue: `gradle/libs.versions.toml` (TOML version catalogue).
- Use `buildConfigField` / `manifestPlaceholders` for environment-specific
  values; never hard-code API keys or URLs in source files.
