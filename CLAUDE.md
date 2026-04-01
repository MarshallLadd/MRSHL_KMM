# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Project Is

MRSHL is a Kotlin Multiplatform (KMM) Wordle clone targeting Android (primary, full Compose UI) and iOS (basic SwiftUI framework integration). It fetches puzzles from the Wordle Answers RapidAPI and validates guesses against the Words API.

## Build & Run Commands

```bash
# Build everything
./gradlew build

# Build Android app only
./gradlew :androidApp:build

# Run all tests (multiplatform common tests)
./gradlew test

# Run only shared module tests
./gradlew :shared:test

# Run Android unit tests
./gradlew :androidApp:testDebugUnitTest

# Run a single test class
./gradlew :shared:testDebugUnitTest --tests "me.pm.marshall.ladd.mrshl.SomeTest"

# Clean build
./gradlew clean
```

iOS builds require Xcode and CocoaPods (`pod install` in the `iosApp/` directory).

## Module Structure

- **`:shared`** — All KMM shared code: domain logic, data layer, ViewModels, and UI state models
- **`:androidApp`** — Android-only: Jetpack Compose screens, Hilt DI setup, Voyager navigation
- **`buildSrc`** — Centralized dependency versions in `Deps.kt`

## Architecture

Clean Architecture with MVVM, strictly layered inside `shared/src/commonMain/`:

```
core/          # Infrastructure: SQLDelight DB, Ktor network clients, platform abstractions
domain/        # Use cases — business rules, no framework dependencies
presentation/  # ViewModels (StateFlow-based) and UI state sealed classes
```

**Data flow:** Ktor fetches puzzle from RapidAPI → cached to SQLDelight → ViewModel observes DB via `Flow` → Compose recomposes on state changes.

**State management:** ViewModels expose `StateFlow<ScreenState>` and accept sealed class `Event` objects. Multiple source flows are combined with `combine()` into a single UI state. The `MultiplatformStateFlow` wrapper in `core/flows/` bridges Kotlin Flow to Swift/iOS consumption.

**Error handling:** A `Result<T>` sealed class (`Success`/`Error`) is used throughout the domain and data layers — avoid throwing exceptions across boundaries.

**DI:** Hilt is Android-only (in `:androidApp`). The shared module constructs dependencies manually or via simple factory functions — no DI framework in `shared`.

## Key Files

- `shared/src/commonMain/.../core/constants/` — Game rules (`MAX_GUESSES`, `WORD_LENGTH`, etc.)
- `shared/src/commonMain/.../core/network/` — Ktor API clients and interfaces for both APIs
- `shared/src/commonMain/.../domain/useCases/` — All business logic lives here
- `shared/src/commonMain/.../presentation/playPuzzle/PlayPuzzleViewModel.kt` — Central game logic
- `shared/src/sqlDelight/database/mrshl.sq` — Full DB schema and queries
- `buildSrc/src/main/kotlin/Deps.kt` — All dependency version constants

## Database

SQLDelight generates type-safe Kotlin from `mrshl.sq`. The single `puzzleEntity` table stores puzzle state including serialized guess letters and tile statuses as concatenated strings. Always regenerate after schema changes with `./gradlew generateSqlDelightInterface`.

## Testing

Tests live in `shared/src/commonTest/`. The testing stack includes `kotlin-test`, AssertK for assertions, and Turbine for Flow/StateFlow testing. Android-specific tests use JUnit 4 + Hilt test utilities.
