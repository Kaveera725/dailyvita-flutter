# DailyVita

**Your daily health, in one place.**

[![CI](https://github.com/YOUR_GITHUB_USERNAME/dailyvita-flutter/actions/workflows/ci.yml/badge.svg)](https://github.com/YOUR_GITHUB_USERNAME/dailyvita-flutter/actions/workflows/ci.yml)
![Flutter](https://img.shields.io/badge/Flutter-3.47.0-02569B?logo=flutter)
![Dart](https://img.shields.io/badge/Dart-3.13.0-0175C2?logo=dart)
![Firebase](https://img.shields.io/badge/Firebase-Auth%20%26%20Firestore-FFCA28?logo=firebase)
![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android)

DailyVita is an offline-first Android health and fitness companion built with Flutter, Drift (SQLite), Riverpod, and Firebase. It brings workouts, nutrition, hydration, sleep, mood tracking, weekly planning, and rule-based progress insights together in one place.

---

## Overview

DailyVita is designed around an **offline-first architecture**: every log, meal, workout, and habit update is written immediately to the local Drift SQLite database so the app remains fast and reliable without network access, then synchronizes bidirectionally with Cloud Firestore when connectivity is available.

---

## Features

- **Auth & Onboarding**: Email/password registration, sign-in, password reset, guided onboarding for body profile & smart goals (with skip support), and auth route guards.
- **Dashboard & Wellness Score**: Daily 0–100 `VitaRing` score, quick water `+1` action, today's planned workout / rest-day card, next planned meal preview, `"Your week"` sparkline card, all-goals-complete banner, and lightweight once-per-day celebrations.
- **Workouts & Active Session**:
  - Typed exercises (`strength`, `bodyweight`, `distance`, `timed`) with adaptive forms, pace/speed calculations, and optional MET calorie estimates.
  - Built-in exercise library, evening wind-down templates, reusable **Routines**, and a Monday–Sunday **Weekly Plan**.
  - Active workout session mode (`/workouts/:id/session`) with persisted crash-safe state, previous set history, automatic PR detection, live stopwatches/timers, and rest timer.
- **Nutrition & Meal Planner**:
  - Meal CRUD grouped by Breakfast, Lunch, Dinner, and Snack with dedicated amount & unit (`g`, `ml`, `serving`) and live per-100 g scaling.
  - Built-in food library, **My Foods** with favorites, one-tap Repeat, and Copy yesterday.
  - 7-day **Meal Planner** (`/food/plan`) with calorie/macro goal comparison, Copy day, Plan from yesterday, and atomic one-tap `"Log it"` with Undo.
- **Habits & Hydration**: Daily water glass counter, sleep duration logging, daily habit completion checklist, and wellness streaks.
- **Mood Journal**: Daily mood (1–5) and energy (1–5) check-ins with optional notes (one entry per day, editable/deletable with Undo).
- **Progress & Insights**: 7-day / 30-day Wellness Score and calorie/workout charts, weight trend chart, personal bests, achievement badges, and rule-based 14-day **Weekly Summary** insights.
- **Profile & Settings**: Editable daily calorie, water, sleep, and macro goals, BMR/TDEE/BMI calculator, weight tracking, kg/lb & km/mi unit toggles, Light/Dark/System theme, manual sync + retry failed items, and logout.
- **Reminders**: Local daily notifications for water, workouts (naming today's planned routine when set), and meals with boot-completed persistence.

---

## Screenshots

> Add screenshots to `docs/screenshots/` before final submission. UI wireframes are documented in [docs/wireframes/README.md](docs/wireframes/README.md).

| Screen | Screenshot | Screen | Screenshot |
| --- | --- | --- | --- |
| Dashboard | ![Dashboard](docs/screenshots/dashboard.png) | Mood Journal | ![Mood](docs/screenshots/mood.png) |
| Workouts | ![Workouts](docs/screenshots/workouts.png) | Progress | ![Progress](docs/screenshots/progress.png) |
| Nutrition | ![Nutrition](docs/screenshots/nutrition.png) | Profile & Settings | ![Profile](docs/screenshots/profile.png) |
| Habits | ![Habits](docs/screenshots/habits.png) | Offline Sync | ![Offline Sync](docs/screenshots/offline-sync.png) |

---

## Tech Stack

| Category | Technology & Version (`pubspec.yaml`) |
| --- | --- |
| Framework | Flutter `3.47.0` (stable) |
| Language | Dart `3.13.0` |
| State Management | `flutter_riverpod` `^3.5.0` |
| Navigation | `go_router` `^18.1.5` |
| Local Database | `drift` `^2.35.4` + `sqlite3_flutter_libs` `^0.6.0+eol` |
| Backend / Auth | `firebase_core` `^5.2.0`, `firebase_auth` `^7.1.0`, `cloud_firestore` `^7.2.0` |
| Connectivity | `connectivity_plus` `^7.3.2` |
| Charts | `fl_chart` `^1.3.2` |
| Notifications | `flutter_local_notifications` `^23.0.4`, `timezone` `^0.11.2`, `flutter_timezone` `^5.1.1` |
| Utilities & UI | `google_fonts` `^9.0.0`, `intl` `^0.20.3`, `uuid` `^4.6.0`, `shared_preferences` `^2.5.6` |
| Testing | `flutter_test`, `integration_test`, `mocktail` `^1.0.5` |

---

## Architecture

DailyVita uses a **clean layered MVVM architecture** with the **Repository pattern** (see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)):

```text
+-------------------------------------------------------------------+
|                        Presentation (UI)                          |
|   Dashboard | Workouts | Nutrition | Habits | Mood | Progress     |
+---------------------------------+---------------------------------+
                                  | watches / dispatches actions
                                  v
+-------------------------------------------------------------------+
|                   Riverpod Providers / Notifiers                  |
+----------------+---------------------------------+----------------+
                 | reads/writes                    | pure logic
                 v                                 v
+---------------------------------+   +-----------------------------+
|          Repositories           |   |      Domain Services        |
|  (Offline-first Drift + Sync)   |   |  (Score, Insights, Goals)   |
+--------+---------------+--------+   +-----------------------------+
         |               |
         | stream reads  | local writes (syncStatus = pending,
         v               |               updatedAt, isDeleted)
+---------------------------------+
|      Drift Local SQLite DB      |  <-- Single source of truth for UI
+----------------+----------------+
                 |
                 | SyncService (when online, last-write-wins)
                 v
+---------------------------------+
|      Cloud Firestore Remote     |
+---------------------------------+
```

---

## Offline-First Sync

1. **Local write first**: Every create, update, or soft delete (`isDeleted = true`) writes to Drift immediately with `syncStatus = pending` and a fresh `updatedAt` timestamp.
2. **Push on reconnect**: When `connectivity_plus` reports an active network connection (or on app resume / manual **Sync now**), `SyncService` pushes `pending` and `failed` rows to Firestore.
3. **Pull incremental changes**: `SyncService` fetches remote documents modified after `lastSyncedAt`.
4. **Last-write-wins**: Incoming remote records are compared by `updatedAt` against local rows; newer local records are never overwritten.
5. **Retry with backoff**: Transient network/timeout failures retry up to 5 times with exponential backoff (`400ms`, `800ms`, `1600ms`, `3200ms`). Permanent per-record errors mark only that record as `failed` so other records keep syncing, and `unauthenticated`/`permission-denied` errors pause sync and prompt re-login without deleting local data.

---

## Data Model

All local tables live in Drift (`schemaVersion = 7`) and mirror `users/{uid}/...` in Cloud Firestore:

| Drift Table | Firestore Collection Path | Purpose |
| --- | --- | --- |
| `Workouts` | `users/{uid}/workouts/{id}` | Logged workouts & reusable routines (`isRoutine`) |
| `WorkoutExercises` | `users/{uid}/workoutExercises/{id}` | Exercises per workout/routine (`strength`, `bodyweight`, `distance`, `timed`) |
| `SetLogs` | `users/{uid}/setLogs/{id}` | Completed sets and PR flags from active workout sessions |
| `WeeklyPlans` | `users/{uid}/weeklyPlans/{id}` | Monday–Sunday routine or rest-day assignments |
| `Meals` | `users/{uid}/meals/{id}` | Logged meals with optional `quantityAmount` and `quantityUnit` |
| `PlannedMeals` | `users/{uid}/plannedMeals/{id}` | Daily planned meals and link to logged meal |
| `CustomFoods` | `users/{uid}/customFoods/{id}` | User-defined per-100 g foods & favorites |
| `WaterLogs` | `users/{uid}/waterLogs/{id}` | Daily water intake (glasses) |
| `SleepLogs` | `users/{uid}/sleepLogs/{id}` | Sleep duration logs (hours) |
| `MoodEntries` | `users/{uid}/moodEntries/{id}` | Daily mood & energy entries |
| `HabitCompletions` | `users/{uid}/habitCompletions/{id}` | Daily habit check-offs |
| `UserGoals` | `users/{uid}/settings/goals` | Daily calorie, macro, water, sleep goals & body profile |
| `BodyMetrics` | `users/{uid}/bodyMetrics/{id}` | Daily body weight logs |

---

## Wellness Score Formula

The daily 0–100 Wellness Score (`WellnessScoreService`) combines five weighted pillars:

- **Calories (25%)**: `100` within +/-10% of the daily calorie goal, linear decay outside that band, `0` when no meals are logged.
- **Workout (25%)**: `100` if at least one workout is logged today, else `0`.
- **Water (20%)**: `min(glasses / waterGoal, 1.0) * 100`.
- **Sleep (15%)**: `min(hours / sleepGoal, 1.0) * 100`.
- **Mood (15%)**: `100` if a mood check-in is logged today, else `0`.

---

## Validation & Error Handling

- Form inputs are validated in `FormValidators` and re-validated at the repository layer, returning `ValidationFailure`.
- Remote Auth and Firestore calls enforce a 15-second timeout and map exceptions through `ErrorMapper` into a sealed 10-type `AppFailure` hierarchy with user-friendly copy from `ErrorMessages`.
- Global uncaught errors are captured via `runZonedGuarded`, `FlutterError.onError`, `PlatformDispatcher.instance.onError`, and `AppLogger` (debug-only console output, PII-redacted, 100-entry ring buffer).
- See [docs/ERROR_HANDLING.md](docs/ERROR_HANDLING.md) and [SECURITY.md](SECURITY.md) for full details.

---

## Testing

- **209 automated unit & widget tests** passing across `test/core/`, `test/domain/`, `test/data/`, and `test/presentation/`, plus **2 end-to-end integration scenarios** in `integration_test/app_test.dart`.
- Full documentation, coverage breakdown, and manual test cases:
  - [docs/TESTING.md](docs/TESTING.md)
  - [docs/TEST_CASES.md](docs/TEST_CASES.md)
  - [docs/UX_AUDIT.md](docs/UX_AUDIT.md)

---

## Project Structure

```text
lib/
  app/            # Root DailyVitaApp and GoRouter configuration
  core/           # Theme, constants, validators, ErrorMapper, AppLogger, NotificationService, shared widgets
  data/           # Drift database/DAOs/migrations, Firestore sources, mappers, offline-first repositories, SyncService
  domain/         # Pure Dart services (WellnessScore, Badges, GoalCalculator, Insights, Celebrations, Scaler)
  presentation/   # Feature screens & ViewModels (Auth, Onboarding, Dashboard, Workouts, Nutrition, Habits, Mood, Progress, Profile)
  providers/      # Riverpod providers & dependency wiring
  main.dart       # App bootstrap with global error handlers
test/
  helpers/        # Shared builders and pumpApp helper
  core/           # Validators, ErrorMapper, UnitsFormatter tests
  domain/         # Pure domain logic tests
  data/           # DAOs, mappers, v1->v7 migrations, SyncService tests
  presentation/   # Feature widget, navigation shell, and accessibility tests
integration_test/ # End-to-end offline-first, CRUD, and auth guard tests
docs/             # Architecture, error handling, testing, UX audit, wireframes, and release docs
```

---

## Getting Started (Windows)

### Prerequisites
- **Flutter SDK**: `3.47.0` (`stable` channel)
- **Android Studio** (with **Android SDK Platform 37** and bundled JDK)
- **Git** and **Firebase CLI** / **FlutterFire CLI** (if re-linking your own Firebase project)

### 1. Clone & Install Dependencies
```powershell
git clone https://github.com/YOUR_GITHUB_USERNAME/dailyvita-flutter.git
cd dailyvita-flutter
flutter pub get
dart run build_runner build --delete-conflicting-outputs
```

### 2. Firebase Setup
*(The repository already includes public client config for the coursework Firebase project. To connect your own Firebase project:)*
1. Create a Firebase project in the Firebase Console and enable **Email/Password Authentication** and **Cloud Firestore**.
2. Install Firebase CLI and FlutterFire CLI, then configure Android (`com.e195569.dailyvita`):
   ```powershell
   npm install -g firebase-tools
   dart pub global activate flutterfire_cli
   firebase login
   flutterfire configure
   firebase deploy --only firestore:rules
   ```

### 3. Run & Test
```powershell
flutter analyze
flutter test
flutter run
```

### 4. Build Signed Release APK
1. Create an upload keystore outside the repository (e.g. `C:\keys\dailyvita-upload.jks`) using Android Studio's JDK `keytool.exe`.
2. Copy `android/key.properties.example` to `android/key.properties` and fill in your keystore path and passwords (never commit `android/key.properties`).
3. Build and verify:
   ```powershell
   flutter build apk --release
   ```
   Output: `build/app/outputs/flutter-apk/app-release.apk`. See [docs/RELEASE_CHECKLIST.md](docs/RELEASE_CHECKLIST.md) for the release smoke-test checklist.

---

## Building the APK in the Cloud

[`.github/workflows/build-apk.yml`](.github/workflows/build-apk.yml) builds the release APK on demand via `workflow_dispatch`:
- If repository secrets `KEYSTORE_BASE64` and `KEYSTORE_PASSWORD` are configured in GitHub Actions, the workflow decodes the keystore to `android/upload.jks`, generates `android/key.properties` (`storeFile=../upload.jks`), and signs the APK.
- If those secrets are not set, Gradle logs a warning and falls back to debug signing so CI builds still succeed.
- Download the generated `DailyVita-release-apk` artifact from the workflow run summary.

---

## Git Workflow

See [docs/GIT_WORKFLOW.md](docs/GIT_WORKFLOW.md) for the branching model (`main` + `feature/*`) and Conventional Commit conventions used throughout development.

---

## Known Limitations & Future Work

- **Approximate nutrition values**: Built-in food library values are standard averages; users can add exact custom foods via **My Foods**.
- **Single-user / Android-only**: Configured and tested for Android (`com.e195569.dailyvita`); iOS and web builds are not targeted.
- **No barcode scanner or wearables integration**: Foods and workouts are logged manually or from templates/routines.
- **Google Fonts offline fallback**: First-launch font fetch falls back to the system sans-serif font when offline.

---

## Academic Context

- **Student**: `YOUR_FULL_NAME` (Student ID: `E195569`)
- **Module**: `YOUR_MODULE_CODE` — Mobile Application Development Coursework
- **Project Area**: Health & Fitness
- **Release APK Download**: `YOUR_GOOGLE_DRIVE_APK_LINK`

> **Disclaimer**: Calorie targets, macronutrient splits, BMR/TDEE/BMI calculations, MET workout calorie estimates, and wellness insights are estimates for informational purposes only and do **not** constitute medical advice.
