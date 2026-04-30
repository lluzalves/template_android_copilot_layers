# <Your App Name> - Agent Guide

> Quick rules + patterns: `.github/copilot-instructions.md`
> Full reference docs: `docs/`

---

## Project

**Package**: `com.example.yourapp`
**Display name**: `Your App`
**Entry point**: `app/src/main/java/.../MainActivity.kt`
**Modules**: `app/` <!-- list additional modules -->

---

## Build

```bash
./gradlew assembleDebug         # debug APK
./gradlew test                  # unit tests
./gradlew connectedAndroidTest  # instrumented tests
```

<!-- Add any project-specific build notes here -->

---

## Package Map

```
app/
  data/
    db/           AppDatabase.kt
    entity/       DB-only entities
    dao/          <!-- list your DAOs -->
    repository/
      interfaces/ <!-- IXxxRepository -->
      room/       <!-- Room implementations -->

  domain/
    model/        <!-- domain models -->

  ui/
    <!-- list your feature packages -->
    components/   <!-- shared composables -->
    navigation/   Destinations.kt, Navigation.kt
    theme/        Color.kt, Type.kt, Theme.kt
  MainActivity.kt
```

---

## Architecture Rules

| Rule | Detail |
|---|---|
| Strings | All in `res/values/strings.xml`; `stringResource(R.string.*)` in composables |
| Navigation | Callbacks only; no NavController in composables |
| ViewModels | <!-- your DI annotation -->; runtime params via injection |
| DB | Entity != Domain; map at repo boundary; never expose entities above `data/` |
| Insets | `navigationBarsPadding()` + `statusBarsPadding()` on every screen root |
| Colours | <!-- your colour rules --> |

---

## Navigation Destinations

| Destination | Screen |
|---|---|
| <!-- Key --> | <!-- Screen --> |
<!-- Add all your destinations -->

---

## Design System

| Token | Value | Usage |
|---|---|---|
| <!-- TokenName --> | <!-- #HEX --> | <!-- Usage --> |

---

## Database

- <!-- Encryption notes if applicable -->
- Repository interfaces in `domain/`; implementations in `data/repository/`.

---

## i18n

Supported locales: <!-- list your locales, e.g. en, pt-rBR, es -->
<!-- If you have a translation pipeline: `python3 scripts/translate_<data>.py report` → `translate` → `review` -->

---

## Generated Code Conventions (KSP — do not read build/ directly)

| Generator | Naming convention | Example |
|---|---|---|
| Room | `<ClassName>_Impl` | `AppDatabase_Impl`, `XxxDao_Impl` |
| <!-- your DI tool --> KSP | factory functions in annotated package | auto-generated module factories |
| Compose compiler | `ComposableSingletons$<FileName>Kt` | internal, never reference directly |

Assume all generated implementations exist at runtime. Do not attempt to write them manually.

---

## Testing

- Unit: <!-- your test libraries -->
- Instrumented: <!-- your UI test approach -->

---

## When to fetch reference docs (mandatory)
- IF touching DB schema, DAOs, migrations → fetch `data/db/AppDatabase.kt` first.
- IF adding a new screen or destination → read `ui/navigation/Destinations.kt` + `ui/navigation/Navigation.kt` first.
- IF task involves strings or translations → read `res/values/strings.xml` first, then the target locale file.
<!-- Add your own IF/THEN routing rules. Mirror what's in copilot-instructions.md. Examples: -->
<!-- - IF working on [feature] → read `docs/guides/<guide>.md` BEFORE generating code. -->
<!-- - IF working on bundled data assets → do NOT read files directly; run `python3 scripts/query_<data>.py --<param> "<value>"` instead. -->
<!-- - IF task involves bulk data updates → run `python3 scripts/<task>.py report` first, then `apply`. -->
<!-- - IF asked about previous decisions or implementation history → read `docs/history/CHANGELOG.md` first, then fetch the relevant phase file. -->

## Key Reference Files

| What | File |
|---|---|
| Quick rules | `.github/copilot-instructions.md` |
<!-- Add links to your heavy docs, e.g.: -->
<!-- | Integration guide | `docs/guides/my-integration.md` | -->
<!-- | Phase history     | `docs/history/CHANGELOG.md`     | -->


