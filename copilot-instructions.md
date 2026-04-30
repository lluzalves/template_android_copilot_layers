# <Your App Name> - Copilot Quick Reference

## Interaction protocol

**New feature / new screen / DB migration / config change:**
Before writing ANY code, you MUST:
1. **Restate** what you understood from the request in 2–3 lines.
2. **Propose** the implementation approach with a short pros/cons table.
3. **List at least one alternative** approach with its trade-offs.
4. **Ask** if the user wants to proceed, adjust, or pick an alternative.
Only write code after the user explicitly confirms.

**Bug fix or refactor touching ≤ 3 files:**
Restate what you understood + confirm approach. No full pros/cons table needed.

**Single-line change or obvious fix:**
Just do it.

After completing any feature, bug fix, or adjustment, you MUST:
- Create a new phase file in `docs/history/phases/phase-NN-<short-slug>.md` (increment NN from the last entry).
- Append one line to `docs/history/CHANGELOG.md` following the existing format:
  `- [Phase NN — Title](phases/phase-NN-<short-slug>.md)  \`YYYY-MM-DD\``
- Never delete or rewrite existing phase files.

**Package**: `com.example.yourapp` | **Display name**: `Your App`
**Module(s)**: `app/` <!-- add DFM modules here -->

## Stack
| Layer | Library/Version |
|---|---|
| UI | Jetpack Compose BOM <!-- version --> |
| DI | <!-- Hilt / Koin + version --> |
| Nav | <!-- Navigation version + approach --> |
| DB | <!-- Room version --> |
| Images | <!-- Coil / Glide version --> |
<!-- Add rows as needed -->

All versions in `gradle/libs.versions.toml`. Always use `libs.*` alias in `build.gradle.kts`.

## Non-negotiable rules
1. No hardcoded strings — every UI text in `res/values/strings.xml`; use `stringResource(R.string.*)`.
2. No NavController in composables — navigation via callbacks only.
3. <!-- Add your DI annotation rule, e.g. @HiltViewModel / @KoinViewModel -->
4. Entity != Domain model — map at repository boundary, never expose Room entities above `data/`.
5. <!-- Add your compileSdk rule -->
6. Apply `navigationBarsPadding()` + `statusBarsPadding()` on every screen root.
<!-- Add project-specific rules here — aim for 8–10 max -->

## UiState pattern
```kotlin
data class XUiState(val isLoading: Boolean = true, val error: String? = null)

// ViewModel annotated with your DI annotation
class XViewModel : ViewModel() {
    private val _uiState = MutableStateFlow(XUiState())
    val uiState: StateFlow<XUiState> = _uiState.asStateFlow()
}

@Composable
fun XScreen(viewModel: XViewModel = /* DI injection */) {
    val s by viewModel.uiState.collectAsState()
    when {
        s.isLoading -> Spinner()
        s.error != null -> ErrorView(s.error!!)
        else -> Content(s)
    }
}
```

## Key files
- Navigation wiring: `<!-- path/to/Navigation.kt -->`
- Destinations: `<!-- path/to/Destinations.kt -->`
- DI root: `<!-- path/to/AppModule.kt -->`
- DB bootstrap: `<!-- path/to/AppDatabase.kt -->`
- Design tokens: `<!-- path/to/Color.kt -->`

## When to fetch reference docs (mandatory)
- IF touching database schema, migrations, or DAOs → fetch `data/db/AppDatabase.kt` first.
- IF adding a new screen → read `ui/navigation/Destinations.kt` + `ui/navigation/Navigation.kt` first.
- IF the task involves strings or translations → read `res/values/strings.xml` first, then the locale file.
<!-- Add your own IF/THEN routing rules. Examples: -->
<!-- - IF working on [feature/layer] → read `docs/guides/<guide>.md` BEFORE generating code. -->
<!-- - IF working on bundled data assets → do NOT read files directly; run `python3 scripts/query_<data>.py --<param> "<value>"` instead. -->
<!-- - IF task involves bulk data updates → run `python3 scripts/<task>.py report` first, then `apply`. -->
- IF asked about previous decisions or implementation history → read `docs/history/CHANGELOG.md` first, then fetch the relevant phase file.

## Generated code conventions (KSP — never read build/ directly)
| Generator | Convention | Example |
|---|---|---|
| Room | `<Class>_Impl` | `AppDatabase_Impl`, `XxxDao_Impl` |
| <!-- DI tool --> KSP | factory functions in annotated package | auto-generated module factories |
| Compose compiler | `ComposableSingletons$<File>Kt` | internal, never reference directly |

Assume all generated implementations exist at runtime. Do not write them manually.

## Full reference docs (open on-demand)
- Architecture + package map: `AGENTS.md`
<!-- Add links to your heavy docs here, e.g.: -->
<!-- - Integration guide: `docs/guides/my-integration.md` -->
<!-- - Phase history: `docs/history/CHANGELOG.md` -->
