# Android Copilot Layers Template

A drop-in starter template for configuring **GitHub Copilot** correctly in any
Android project that follows a **Clean / Layered Architecture** (presentation →
domain ← data).

---

## What's inside

| File | Purpose |
|------|---------|
| `.github/workflows/copilot-setup-steps.yml` | Tells Copilot's ephemeral environment how to set up JDK 17, cache Gradle artifacts and download project dependencies before Copilot starts working. |
| `.github/copilot-instructions.md` | Custom instructions that Copilot reads automatically. Describes the three-layer architecture, naming conventions, DI rules, testing patterns and code-style guidelines so Copilot generates correctly structured Android code. |

---

## Quick start

1. **Copy the two files** into your existing Android repository:

   ```
   .github/
   ├── copilot-instructions.md
   └── workflows/
       └── copilot-setup-steps.yml
   ```

2. **Merge to your default branch** – the `copilot-setup-steps.yml` workflow
   only takes effect once it is on the default branch.

3. *(Optional)* **Edit `copilot-instructions.md`** to match your project's
   actual package name, minimum SDK, DI framework, etc.

4. *(Optional)* **Tune the setup steps** – if your project uses a different JDK
   version or a custom Gradle task to warm up the cache, update
   `copilot-setup-steps.yml` accordingly.

5. Open an issue and assign it to **@Copilot** – the setup steps will run
   automatically before Copilot begins working.

---

## Architecture overview

```
app/src/main/java/<package>/
├── presentation/   # Jetpack Compose screens + ViewModels
├── domain/         # Use cases + repository interfaces (pure Kotlin)
└── data/           # Repository implementations + Room/Retrofit/DataStore
```

Dependencies point **inward only**: `presentation` and `data` both depend on
`domain`; they never depend on each other.

See [`.github/copilot-instructions.md`](.github/copilot-instructions.md) for
the full set of conventions Copilot will follow.

---

## Requirements

- Android Gradle Plugin **8.x**
- Kotlin **2.x**
- JDK **17** (Temurin distribution)
- Hilt for dependency injection
- Jetpack Compose for UI