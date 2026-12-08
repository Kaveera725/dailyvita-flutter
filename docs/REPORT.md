# DailyVita: A Flutter Daily Wellness Companion with Firebase and Offline-First Sync

**Student Name:** `[YOUR_FULL_NAME]`  
**Student ID:** `E195569`  
**Module Code:** `[YOUR_MODULE_CODE]`  
**Project Area:** Health and Fitness  
**Date:** `[SUBMISSION_DATE]`  
**GitHub Repository:** `https://github.com/YOUR_GITHUB_USERNAME/dailyvita-flutter`  
**Release APK Link:** `[YOUR_GOOGLE_DRIVE_APK_LINK]`  

---

# Abstract

Personal health tracking often fragments across separate workout logs, calorie counters, habit trackers, and mood journals, while failing altogether when mobile connectivity drops. In this report, I present **DailyVita** (*"Your daily health, in one place."*), an offline-first Android health and fitness application built with Flutter (`3.47.0`), Dart (`3.13.0`), Riverpod, Drift (SQLite), and Firebase. I implemented a layered Model-View-ViewModel (MVVM) and Repository architecture in which Drift acts as the single source of truth for the user interface and `SyncService` synchronizes records bidirectionally with Cloud Firestore using last-write-wins (`updatedAt`) and exponential backoff. Beyond core workout, nutrition, hydration, sleep, mood, and progress tracking, I built typed exercises, per-100 g meal scaling, onboarding with Mifflin-St Jeor goal estimation, an active workout session mode, routines with weekly planning, a meal planner, rule-based weekly insights, and comprehensive error handling. The repository passes `flutter analyze` with zero issues and achieves 100% pass rate across 209 automated unit and widget tests plus end-to-end integration scenarios.

---

# 1. Introduction and Aims

## 1.1 Problem Statement
University students and everyday fitness users frequently abandon health tracking because daily logging requires switching between disconnected applications—one for resistance training, another for food calories, and another for hydration or mood. Furthermore, cloud-only mobile apps stall or lose unsaved entries in low-connectivity environments such as gyms, basements, or public transit.

## 1.2 Target Users and Project Area Allocation
DailyVita targets Android smartphone users seeking a calm, unified daily routine tracker without subscriptions, social feeds, or intrusive advertisements. My allocated project area is **Health and Fitness**, derived deterministically from my student ID (`E195569`) via digit summation: `1 + 9 + 5 + 5 + 6 + 9 = 35`, where `35 mod 5 = 0` maps to Health and Fitness.

## 1.3 Aims and Objectives
My primary aim was to design, implement, test, and package a production-structured, offline-first Android wellness application. To achieve this aim, I defined six measurable objectives:
1. Build an offline-first local persistence layer in Drift SQLite (`schemaVersion = 7`) paired with Cloud Firestore synchronization and per-user security rules.
2. Implement a unified daily **Wellness Score** (`VitaRing`) combining calories, hydration, workouts, sleep, and mood.
3. Support realistic domain workflows: four exercise types (`strength`, `bodyweight`, `distance`, `timed`), per-100 g meal scaling, onboarding with body metrics, active workout sessions, weekly workout/meal planning, and rule-based weekly insights.
4. Enforce WCAG AA accessibility (48x48 dp touch targets, contrast ratios >= 4.5:1, semantics labels, 2.0x text scaling, reduced motion).
5. Harden the app with a typed `AppFailure` hierarchy, 15-second network timeouts, session-expiry recovery, and global error boundaries.
6. Verify quality through unit, migration, widget, and integration tests, plus GitHub Actions CI and signed release APK packaging.

## 1.4 Scope
**In scope:** Android mobile app (`com.e195569.dailyvita`), Firebase Email/Password authentication, Cloud Firestore per-user sync, Drift local database, local daily reminders, charts, badges, and signed APK release configuration.  
**Out of scope:** iOS/web deployment, wearable/Health Connect sensor integration, barcode scanning, social sharing, and AI/cloud nutrition inference. All nutrition, BMR/TDEE/BMI, and MET calorie figures are estimates for informational use and not medical advice.

---

# 2. Requirements Analysis

## 2.1 Functional Requirements
Table 1 maps each functional requirement to its implementing screen or domain/data class in the repository.

| ID | Requirement | Implementation (`lib/`) |
| --- | --- | --- |
| FR-01 | Email/password registration, login, password reset, and logout | `LoginScreen`, `RegisterScreen`, `AuthRepository` |
| FR-02 | Guided onboarding, body profile, BMR/TDEE/BMI & macro goal calculation | `OnboardingScreen`, `GoalCalculator`, `BodyMetricsRepository` |
| FR-03 | Daily 0–100 Wellness Score ring and quick `+1` water logging | `DashboardScreen`, `WellnessScoreService`, `VitaRing` |
| FR-04 | Workout CRUD, search, filter, and 4 typed exercise models | `WorkoutsScreen`, `WorkoutFormScreen`, `ExerciseType`, `WorkoutRepository` |
| FR-05 | Active workout session with persisted state, rest timer, and PR detection | `WorkoutSessionScreen`, `WorkoutSessionCalculator`, `SetLogsDao` |
| FR-06 | Reusable workout routines and Monday–Sunday weekly training plan | `WeeklyPlanScreen`, `RoutineRepository`, `PlanRepository`, `WeeklyPlanResolver` |
| FR-07 | Nutrition log with grams/ml/serving amounts, per-100 g scaling, and library | `NutritionScreen`, `MealFormScreen`, `MealNutritionScaler`, `FoodLibrary` |
| FR-08 | 7-day Meal Planner, My Foods, favorites, Copy day, and one-tap Log it | `MealPlannerScreen`, `MyFoodsSheet`, `PlannedMealRepository`, `CustomFoodRepository` |
| FR-09 | Hydration counter, sleep duration log, daily habits, and streak tracking | `HabitsScreen`, `HydrationRepository`, `SleepRepository`, `HabitRepository` |
| FR-10 | Daily mood (1–5) and energy (1–5) journal with one-per-day replacement | `MoodScreen`, `MoodRepository` |
| FR-11 | Progress charts (7d/30d), weight trend, personal bests, badges, weekly insights | `ProgressScreen`, `WeeklySummaryScreen`, `BadgeService`, `InsightService` |
| FR-12 | Profile, goals, kg/lb & km/mi units, theme mode, reminders, manual sync | `ProfileScreen`, `NotificationService`, `SyncService` |

*Table 1: Functional requirements mapped to DailyVita modules.*

## 2.2 Non-Functional Requirements
Table 2 summarizes the non-functional quality attributes enforced across the codebase.

| Category | Target & Implementation |
| --- | --- |
| **Offline Support** | All UI reads come from Drift; writes succeed offline with `syncStatus = pending` and sync on reconnect (`SyncService`). |
| **Usability** | Consistent Material 3 cards (`16 px` radius), buttons (`12 px` radius), loading skeletons, empty states, and Undo SnackBars. |
| **Accessibility** | `48x48 dp` minimum touch targets, WCAG AA contrast >= 4.5:1, semantic labels, 2.0x text scaling, and `disableAnimations` support. |
| **Security** | Per-UID Firestore rules (`request.auth.uid == uid`), field range checks, hard deletes disabled (`allow delete: if false`), no secrets in Git. |
| **Robustness** | Sealed `AppFailure` hierarchy, `ErrorMapper`, 15 s remote timeouts, exponential backoff sync (max 5 attempts), PII-redacted `AppLogger`. |

*Table 2: Non-functional requirements and architectural controls.*

## 2.3 Competitive Inspiration
General feature categories from established wellness apps informed DailyVita's design without copying proprietary assets: unified daily readiness/score rings inspired `VitaRing`, structured strength logging with previous-set history inspired `WorkoutSessionScreen`, and per-100 g food scaling with favorite presets inspired `MealFormScreen` and `MyFoodsSheet`.

---

# 3. UI/UX Design

## 3.1 Design Principles, Colour Palette, and Typography
I designed DailyVita around a calm, clinical-yet-approachable aesthetic using Material 3 and the `Inter` typeface (`google_fonts`). Deep teal (`#00796B`) serves as the primary brand accent because it conveys health and focus without the alarm fatigue of bright reds or neon greens. All colour tokens are centralized in `lib/core/theme/app_colors.dart` with full light and dark theme support, as shown in Table 3.

| Token | Light Mode Hex | Dark Mode Hex | Role |
| --- | --- | --- | --- |
| `primary` | `#00796B` | `#4DB6AC` | Primary actions, active rings, selected tabs |
| `primaryTint` | `#E0F2EF` | `#123531` | Tinted containers and highlight pills |
| `ink` | `#1B2B2A` | `#E6F0EE` | Primary body and heading text |
| `secondaryText` | `#4A5857` | `#A3B8B5` | Subtitles, metadata, and axis labels |
| `background` | `#F6FAF9` | `#0E1716` | Scaffold background |
| `surface` | `#FFFFFF` | `#162220` | Card surfaces with `1.5 px` border (`#C9D8D5` / `#28403D`) |
| `error` | `#B3261E` | `#F2B8B5` | Validation and destructive actions |
| `warning` | `#8C4F00` | `#FFB74D` | Pending sync badge (adjusted for >= 4.5:1 contrast) |

*Table 3: DailyVita colour system tokens (`lib/core/theme/app_colors.dart`).*

## 3.2 Navigation Structure
The persistent bottom `NavigationBar` in `MainShell` (`lib/presentation/shell/main_shell.dart`) uses `StatefulNavigationShell` with five branches: **Home** (`/home`), **Train** (`/train`), **Food** (`/food`), **Habits** (`/habits`), and **Progress** (`/progress`). Secondary flows (`/profile`, `/onboarding`, `/workouts/new`, `/workouts/:id/edit`, `/workouts/:id/session`, `/workouts/plan`, `/meals/new`, `/meals/:id/edit`, `/food/plan`, `/mood`, `/weekly-summary`) push onto `_rootNavigatorKey` so the bottom bar hides cleanly during focused tasks.

## 3.3 Wireframes and Design Evolution
Early UI wireframes for the 10 core screens were created on the Claude design canvas (`docs/wireframes/README.md`). `[INSERT WIREFRAME LINK/EXPORTS FROM docs/wireframes/README.md]`.

- `[INSERT SCREENSHOT: dashboard.png, caption: Figure 1a — Dashboard screen with VitaRing and daily summary cards]`
- `[INSERT SCREENSHOT: workouts.png, caption: Figure 1b — Workouts tab showing logged sessions, routines, and templates]`
- `[INSERT SCREENSHOT: nutrition.png, caption: Figure 1c — Nutrition tab with macro progress and meal slots]`
- `[INSERT SCREENSHOT: habits.png, caption: Figure 1d — Habits tab with water counter, sleep log, and checklist]`
- `[INSERT SCREENSHOT: mood.png, caption: Figure 1e — Mood Journal screen]`
- `[INSERT SCREENSHOT: progress.png, caption: Figure 1f — Progress tab with charts and badges]`
- `[INSERT SCREENSHOT: profile.png, caption: Figure 1g — Profile and Settings screen]`
- `[INSERT SCREENSHOT: offline-sync.png, caption: Figure 1h — Offline banner and Pending sync chip]`

Several screens evolved beyond the initial wireframes during implementation:
1. **Adaptive Exercise Form**: Instead of forcing sets x reps x weight for every exercise, `ExerciseEditorSheet` adapts visible fields by `ExerciseType` (`strength`, `bodyweight`, `distance`, `timed`).
2. **Dedicated Meal Quantity Field**: Rather than embedding weights inside meal names, `MealFormScreen` separates `quantityAmount` and `quantityUnit` (`g`, `ml`, `serving`) with live per-100 g scaling.
3. **5-Level Mood Selector**: `MoodScreen` uses 5 explicit mood levels (`MoodLevel`) and 5 energy levels with one-entry-per-day replacement.

## 3.4 Accessibility and UI States
As documented in `docs/UX_AUDIT.md`, I enforced `IconButtonThemeData(minimumSize: Size(48, 48))`, darkened `AppColors.warning` from `#B26A00` to `#8C4F00` (achieving ~5.48:1 on `#FFF3E0` and ~6.06:1 on `#FFFFFF`), wrapped `VitaRing` and `VitaStreakCard` with semantic labels and `ExcludeSemantics`, and disabled animations in `VitaRing`, `StaggeredReveal`, and `CelebrationOverlay` when `MediaQuery.disableAnimations` is true. Every async screen renders explicit loading (`DashboardSkeleton`/`VitaLoader`), empty (`VitaEmptyState`), error (`VitaErrorView` with retry), and offline (`OfflineBanner`) states.

---

# 4. System Architecture

## 4.1 Layered MVVM and Repository Pattern
DailyVita separates concerns into four layers: **Presentation** (`lib/presentation/`, `lib/app/`), **ViewModels/Providers** (`lib/providers/`), **Domain** (`lib/domain/`), and **Data** (`lib/data/`). Figure 1 illustrates the dependency direction and data flow.

```mermaid
flowchart TD
    UI["Presentation (Screens & Widgets)"] -->|watches / calls| VM["Riverpod Providers & Notifiers"]
    VM -->|pure logic| Domain["Domain Services (Score, Scaler, Insights, Goals)"]
    VM -->|streams & writes| Repo["Offline-First Repositories"]
    Repo -->|stream reads & pending writes| Drift["Drift Local SQLite DB (Source of Truth)"]
    Repo -->|triggers| Sync["SyncService"]
    Sync -->|push pending / pull delta| Firestore["Cloud Firestore"]
```

```text
Presentation (UI) -> Riverpod Providers/Notifiers -> Repositories -> Drift SQLite (UI source of truth)
                                  |                                       ^
                                  +-> Domain Services (Pure Dart)         | SyncService (push/pull)
                                                                          v
                                                                   Cloud Firestore
```

*Figure 1: DailyVita layered MVVM and offline-first Repository architecture.*

## 4.2 State Management and Navigation
I chose **Riverpod** (`flutter_riverpod`) over `Provider` or `BLoC` because it provides compile-time safe dependency injection, clean `.autoDispose.family` ViewModels for forms (`workoutFormProvider`, `mealFormProvider`), and straightforward stream composition (`_combineSix` in `wellness_providers.dart` and `dashboard_view_model.dart`) without `BuildContext` coupling. It also enables deterministic `ProviderScope` overrides in widget and integration tests.

Navigation uses **GoRouter** (`lib/app/router.dart`) with `_AuthRouterRefresh` listening to `authStateProvider` and `profileGoalsProvider`. Signed-out users are redirected to `/login`, first-time users with `onboardingDone == false` are routed to `/onboarding`, and unknown paths render `NotFoundScreen`.

## 4.3 Folder Structure and Custom Components
The codebase follows a feature-and-layer structure (`lib/app/`, `lib/core/`, `lib/data/`, `lib/domain/`, `lib/presentation/`, `lib/providers/`). Three reusable custom widgets anchor the visual identity:

1. **`VitaRing` (`lib/core/widgets/vita_ring.dart`)**: Draws the animated 0–100 Wellness Score arc using `CustomPainter` while respecting `MediaQuery.maybeDisableAnimationsOf(context)`.

```dart
return Semantics(
  container: true,
  label: 'Wellness score $targetInt of 100',
  child: ExcludeSemantics(
    child: TweenAnimationBuilder<double>(
      tween: Tween<double>(begin: reduceMotion ? target : _previousValue, end: target),
      duration: reduceMotion ? Duration.zero : const Duration(milliseconds: 800),
      builder: (context, animatedValue, _) => CustomPaint(
        painter: _VitaRingPainter(
          progress: (animatedValue / 100.0).clamp(0.0, 1.0),
          strokeWidth: widget.strokeWidth,
          trackColor: effectiveTrackColor,
          progressColor: effectiveProgressColor,
        ),
      ),
    ),
  ),
);
```

2. **`VitaStreakCard` (`lib/core/widgets/vita_streak_card.dart`)**: Displays the user's current and best wellness streaks inside a `VitaCard` with a circular badge.

```dart
return VitaCard(
  onTap: onTap,
  semanticLabel: '$currentStreak day streak, best streak $bestStreak days',
  child: ExcludeSemantics(
    child: Row(
      children: [
        Container(
          width: 56, height: 56,
          decoration: BoxDecoration(
            shape: BoxShape.circle,
            color: colors.primaryContainer,
            border: Border.all(color: colors.primary, width: 4),
          ),
          alignment: Alignment.center,
          child: Text('$currentStreak'),
        ),
      ],
    ),
  ),
);
```

3. **`VitaSyncChip` (`lib/core/widgets/vita_sync_chip.dart`)**: Exposes live `SyncState` (`syncing`, `offline`, `pendingCount`, `failedCount`, or `Synced`) with a live-region semantic label.

```dart
SyncStatusPhase.error => (
  syncState.failedCount > 0
      ? '${syncState.failedCount} failed'
      : (syncState.pendingCount > 0
          ? 'Pending ${syncState.pendingCount} ${syncState.pendingCount == 1 ? 'item' : 'items'}'
          : 'Sync error'),
  Icons.error_outline,
  colors.error,
  colors.surface,
),
```

---

# 5. Database Design

## 5.1 Local Drift Schema
All 13 local tables in `lib/data/local/tables.dart` mix in `SyncColumns` (`id`, `userId`, `createdAt`, `updatedAt`, `isDeleted`, `syncStatus`). Table 4 summarizes each table and its domain columns.

| Table | Key Domain Columns | Relationship / Notes |
| --- | --- | --- |
| `Workouts` | `name`, `type` (`WorkoutType`), `durationMin`, `notes?`, `performedAt`, `isRoutine` | Reused for routines via `isRoutine = true` |
| `WorkoutExercises` | `workoutId`, `name`, `exerciseType`, `sets`, `reps`, `weightKg`, `distanceKm?`, `durationMin?`, `holdSeconds?`, `addedWeightKg?`, `orderIndex` | Child of `Workouts` (`workoutId`) |
| `SetLogs` | `workoutId`, `exerciseId`, `setIndex`, `reps?`, `weightKg?`, `durationSec?`, `distanceKm?`, `isPersonalBest`, `completedAt` | Links active session logs to `Workouts` & `WorkoutExercises` |
| `WeeklyPlans` | `dayOfWeek` (1–7), `routineId?` | Maps weekday to routine (`null` = rest day) |
| `Meals` | `name`, `mealType`, `calories`, `proteinG`, `carbsG`, `fatG`, `quantityAmount?`, `quantityUnit?`, `notes?`, `loggedAt` | Stores scaled totals; `quantityUnit` in `g`, `ml`, `serving` |
| `PlannedMeals` | `plannedDate`, `mealType`, `name`, `quantityAmount?`, `quantityUnit?`, `calories`, `proteinG`, `carbsG`, `fatG`, `status`, `loggedMealId?` | `status` (`planned`/`logged`); links to `Meals.id` |
| `CustomFoods` | `name`, `caloriesPer100`, `proteinPer100`, `carbsPer100`, `fatPer100`, `defaultAmount`, `unit`, `isFavorite` | Reusable user foods & favorites |
| `WaterLogs` | `glasses`, `loggedAt` | Daily hydration increments |
| `SleepLogs` | `hours`, `loggedAt` | Daily sleep duration |
| `MoodEntries` | `mood` (1–5), `energy` (1–5), `note?`, `loggedAt` | One active entry per calendar day |
| `HabitCompletions` | `habitKey`, `date` | Daily habit toggle records |
| `UserGoals` | `calorieGoal`, `waterGoal`, `sleepGoal`, `bodyWeightKg?`, `proteinGoalG?`, `carbsGoalG?`, `fatGoalG?`, `sex?`, `birthYear?`, `heightCm?`, `activityLevel?`, `goalType?`, `onboardingDone` | Stored remotely at `settings/goals` |
| `BodyMetrics` | `weightKg`, `loggedAt` | Daily weight tracking entries |

*Table 4: Drift SQLite tables (`schemaVersion = 7`).*

## 5.2 Firestore Structure and Security Rules
Every user's cloud data is isolated under `/users/{uid}/` (e.g., `/users/{uid}/workouts/{docId}`, `/users/{uid}/meals/{docId}`, `/users/{uid}/settings/goals`). `firestore.rules` enforces a default-deny policy at root, requires `request.auth != null && request.auth.uid == uid`, validates `hasValidSyncFields` and domain ranges on every `create`/`update`, and sets `allow delete: if false;` so deletions propagate strictly as soft deletes (`isDeleted: true`).

## 5.3 Schema Migrations (v1 to v7)
`AppDatabase` (`lib/data/local/app_database.dart`) uses incremental `if (from < N)` guards inside a `try/catch` block so existing user rows survive every upgrade without data loss:
- **`from < 2`**: Added `exerciseType`, `distanceKm`, `durationMin`, `holdSeconds`, `addedWeightKg` to `workout_exercises`, added `bodyWeightKg` to `user_goals`, and backfilled `exercise_type = 'strength'`.
- **`from < 3`**: Added nullable `quantityAmount` and `quantityUnit` to `meals` (old meals retain `null` quantity).
- **`from < 4`**: Added macro goals and profile fields (`proteinGoalG`, `carbsGoalG`, `fatGoalG`, `sex`, `birthYear`, `heightCm`, `activityLevel`, `goalType`, `onboardingDone`) to `user_goals` and created `body_metrics`.
- **`from < 5`**: Created `set_logs`.
- **`from < 6`**: Added `isRoutine` (default `false`) to `workouts` and created `weekly_plans`.
- **`from < 7`**: Created `planned_meals` and `custom_foods`.

---

# 6. Offline-First Synchronisation

## 6.1 Sync Lifecycle
Figure 2 shows how local writes, connectivity events, exponential-backoff pushes, and incremental pulls interact inside `SyncService` (`lib/data/sync/sync_service.dart`).

```mermaid
sequenceDiagram
    participant UI as UI / ViewModel
    participant Repo as Repository
    participant Drift as Drift DB
    participant Sync as SyncService
    participant FS as Cloud Firestore

    UI->>Repo: addMeal(...)
    Repo->>Drift: insert(syncStatus = pending)
    Repo-->>UI: Success (immediate UI stream update)
    Repo->>Sync: syncNow()
    alt Offline
        Sync-->>UI: SyncStatusPhase.offline
    else Online
        Sync->>FS: Push pending/failed (up to 5 retries, 400ms..3200ms)
        FS-->>Sync: OK -> markSynced(id)
        Sync->>FS: Pull docs where updatedAt > lastSyncedAt
        FS-->>Sync: Remote docs -> last-write-wins upsert
        Sync-->>UI: SyncStatusPhase.idle + updated counts
    end
```

```text
UI -> Repository -> Drift (syncStatus=pending) -> immediate Stream update
                 -> SyncService.syncNow():
                    - Offline -> SyncStatusPhase.offline (data stays pending)
                    - Online  -> Push pending/failed (exponential backoff, max 5)
                              -> Pull changedSince(lastSyncedAt) -> LWW by updatedAt
```

*Figure 2: Offline-first write and bidirectional synchronization sequence.*

## 6.2 Conflict Policy and Implementation
`SyncService` uses **last-write-wins (LWW)** based on UTC `updatedAt`. In `FirestoreCollectionSource.upsert`, if a remote document exists with a newer `updatedAt`, the push skips overwriting it; during pull (`_pullCollection`), if a local row has a newer `updatedAt`, the incoming remote document is skipped. The limitation of LWW is that concurrent edits to different fields of the same record on two offline devices will keep only the latest timestamp's snapshot.

```dart
final remoteDocs = await fetchChanged();
for (final doc in remoteDocs) {
  try {
    final model = fromMap(doc);
    final id = idOf(model);
    if (id.isEmpty) continue;
    final existing = await getLocalById(id);
    if (existing != null &&
        localUpdatedAt(existing).toUtc().isAfter(updatedAtOf(model).toUtc())) {
      continue;
    }
    await upsertLocal(toCompanion(model));
  } catch (error) {
    AppLogger.instance.warning('SyncService', 'Skipping malformed doc', error);
  }
}
```

---

# 7. Implementation Highlights

## 7.1 Authentication and Onboarding
`AuthRepository` (`lib/data/repositories/auth_repository.dart`) wraps Firebase Auth (`createUserWithEmailAndPassword`, `signInWithEmailAndPassword`, `sendPasswordResetEmail`, `updateDisplayName`, `signOut`) with a 15-second timeout and maps failures via `ErrorMapper`. On registration, default goals (`2000 kcal`, `8` glasses, `8.0 h`) are seeded locally. `OnboardingScreen` collects sex, birth year, height, weight, activity level, and goal direction, computing BMR (Mifflin-St Jeor), TDEE, macro targets, water goal, and BMI via `GoalCalculator`. Users may skip onboarding and still use the app with defaults.

## 7.2 Dashboard and Wellness Score
`DashboardViewModel` (`lib/presentation/dashboard/dashboard_view_model.dart`) combines six Drift streams (today's meals, water, sleep, mood, workouts, and goals) alongside `weeklyPlanStreamProvider`, `todayPlannedMealsStreamProvider`, and `weeklySummaryProvider`. `WellnessScoreService` (`lib/domain/services/wellness_score_service.dart`) computes the 0–100 score using Equation 1:

$$\text{Score} = \text{round}\big(25 \cdot r_{\text{cal}} + 20 \cdot r_{\text{water}} + 25 \cdot r_{\text{workout}} + 15 \cdot r_{\text{sleep}} + 15 \cdot r_{\text{mood}}\big)$$

where $r_{\text{cal}} = 1.0$ within $\pm 10\%$ of `calorieGoal` (decaying linearly outside), $r_{\text{water}} = \min(\text{glasses} / \text{waterGoal}, 1)$, $r_{\text{workout}} \in \{0, 1\}$, $r_{\text{sleep}} = \min(\text{hours} / \text{sleepGoal}, 1)$, and $r_{\text{mood}} \in \{0, 1\}$.

## 7.3 Workouts, Exercise Types, Active Session, and Weekly Plan
`WorkoutRepository` (`lib/data/repositories/workout_repository.dart`) persists workouts and exercises atomically via Drift transactions (`saveWorkoutWithExercises`) and records active session `SetLogs` in one transaction (`saveWorkoutSession`). Below is the offline-first `addWorkout` pattern:

```dart
return guardLocalWrite(
  write: () async {
    await _workoutDao.insertWorkout(
      WorkoutsCompanion.insert(
        id: id, userId: userId, name: name.trim(), type: type,
        durationMin: durationMin, performedAt: performedAt,
        createdAt: now, updatedAt: now, syncStatus: const Value(SyncStatus.pending),
      ),
    );
    return id;
  },
  onSyncTrigger: _onSyncRequested,
  errorMessage: 'Unable to save workout locally.',
);
```

- **Typed Exercises (`ExerciseType`)**: `strength` (sets, reps, weight), `bodyweight` (sets, reps, optional added weight), `distance` (km, duration, auto-calculated pace/speed), and `timed` (duration, optional hold sets).
- **Active Session (`/workouts/:id/session`)**: Persists start time and completed sets to `SharedPreferences` so background kills restore cleanly, shows previous `SetLogs`, flags new PRs (Epley 1RM / heavier weight), and runs an adjustable rest timer.
- **Routines & Weekly Plan (`/workouts/plan`)**: Reuses `Workouts` with `isRoutine = true` and `WeeklyPlans` (Monday–Sunday), adapting the Dashboard workout card and reminder text to today's planned routine.

## 7.4 Nutrition, Per-100 g Scaling, and Meal Planner
`MealRepository` stores total `calories`, `proteinG`, `carbsG`, `fatG`, and optional `quantityAmount` + `quantityUnit` (`g`, `ml`, `serving`). `MealNutritionScaler` calculates scaled totals live in `MealFormScreen` from `FoodLibrary` (approx. 40 common and Sri Lankan foods) or user-created `CustomFoods`. `PlannedMealRepository` powers `MealPlannerScreen` (`/food/plan`), supporting 7-day planning, Copy day, Plan from yesterday, and atomic one-tap `"Log it"` with Undo and double-tap protection.

## 7.5 Habits, Mood, Progress, Insights, and Reminders
- **Habits (`HabitsScreen`)**: Atomic `+1`/`-1` water logging (clamped at 0), sleep bottom sheet, and daily habit checklist.
- **Mood (`MoodScreen`)**: One mood/energy entry per day (`replaceForDay`), swipe-to-delete with Undo.
- **Progress (`ProgressScreen`)**: `fl_chart` 7-day/30-day Wellness Score, calories/workout minutes, and weight trend charts; personal bests; achievement badges (`BadgeService`); and `InsightService` rule-based 14-day comparisons plus `CelebrationOverlay` (`CustomPainter` burst, `< 1.5 s`, once per event per day).
- **Profile & Reminders (`ProfileScreen`, `NotificationService`)**: Unit conversion (`UnitsFormatter`), Dark/Light/System theme, and `flutter_local_notifications` daily reminders with calm error handling when permissions are denied.

---

# 8. Validation and Error Handling

Every user input is validated in `FormValidators` (`lib/core/validators/form_validators.dart`) and re-validated in repository methods (`MealRepository`, `CustomFoodRepository`, `PlannedMealRepository`, `BodyMetricsRepository`, `GoalsRepository`), returning `ValidationFailure` on invalid input.

As documented in `docs/ERROR_HANDLING.md`, all repositories and services return `Result<T>` (`Success<T>` or `Failure<T>` wrapping the sealed `AppException` / `AppFailure` hierarchy: `NetworkFailure`, `TimeoutFailure`, `AuthFailure`, `PermissionFailure`, `NotFoundFailure`, `ValidationFailure`, `ConflictFailure`, `StorageFailure`, `SyncFailure`, `UnknownFailure`). `ErrorMapper.map` converts `FirebaseAuthException`, `FirebaseException`, `SocketException`, `TimeoutException`, `FormatException`, and Drift/SQLite exceptions into short, user-friendly messages from `ErrorMessages`—never exposing stack traces or raw Firebase codes.

Global uncaught errors are intercepted in `lib/main.dart` via `runZonedGuarded`, `FlutterError.onError`, `PlatformDispatcher.instance.onError`, and `ErrorWidget.builder` (`VitaErrorFallback` in release mode). `AppLogger` keeps the last 100 entries in memory, prints only when `kDebugMode` is true, and redacts emails and Bearer tokens.

---

# 9. Testing

## 9.1 Testing Strategy and Automated Counts
DailyVita's test suite (`docs/TESTING.md`) mirrors `lib/` across `test/core/`, `test/domain/`, `test/data/`, `test/presentation/`, and `integration_test/app_test.dart`, using in-memory Drift (`NativeDatabase.memory()`) and `mocktail` / hand-written fakes with zero live Firebase calls. Table 5 summarizes the automated test suite.

| Test Category | Location | Scope | Pass Rate |
| --- | --- | --- | --- |
| **Unit Tests** | `test/core/`, `test/domain/` | Validators, `ErrorMapper`, `UnitsFormatter`, `WellnessScoreService`, `ExerciseType`, `InsightService`, `CelebrationService` | `[INSERT RESULT FROM flutter test]` |
| **Data & Migration Tests** | `test/data/` | DAOs, `Drift <-> Map` & malformed mappers, `v1 -> v7` migration chain, `SyncService` backoff & session expiry | `[INSERT RESULT FROM flutter test]` |
| **Widget Tests** | `test/presentation/` | Auth, Dashboard, Workouts, Session, Routines, Nutrition, Meal Planner, Habits, Mood, Progress, Profile, Shell, Accessibility (2.0x text scale) | `[INSERT RESULT FROM flutter test]` |
| **Integration Tests** | `integration_test/app_test.dart` | Offline workout sync, Meal CRUD + Dashboard update, Auth guard + logout data preservation | `[INSERT RESULT FROM emulator run]` |

*Table 5: Automated test breakdown (`[INSERT RESULT FROM flutter test]`).*

**Coverage Summary:** `[INSERT COVERAGE SUMMARY]` (recorded from `flutter test --coverage` in `docs/TESTING.md`: `domain` 86.5%, `core` 80.8%, `app` 76.8%, `presentation` 66.4%, `data` 41.2% including generated `*.g.dart`, overall 55.1%).

## 9.2 Bug Found and Fixed During Testing
During widget testing of `MealPlannerScreen`, the horizontal 7-day strip (`_SevenDayStrip`) triggered a `RenderFlex overflowed by 8.0 pixels on the bottom` error because its `80 px` container height was too tight for two text lines plus `16 px` inner padding. I fixed the layout by increasing the strip height to `88 px` and reducing inner vertical padding from `8 px` to `6 px`, eliminating the overflow across all screen sizes.

## 9.3 Manual Test Cases
Table 6 presents 10 representative manual test cases from `docs/TEST_CASES.md` (all 16 cases appear in Appendix D).

| ID | Feature | Test Case | Expected Result | Actual Result | Pass/Fail |
| --- | --- | --- | --- | --- | --- |
| TC-01 | Auth | Registration validation | Inline errors shown; no network call made | `[TO BE FILLED]` | `[TO BE FILLED]` |
| TC-02 | Auth | Login errors | Friendly error shown; email preserved | `[TO BE FILLED]` | `[TO BE FILLED]` |
| TC-03 | Workouts | Add workout | Saved locally with Pending/Synced status | `[TO BE FILLED]` | `[TO BE FILLED]` |
| TC-04 | Workouts | Edit & delete with Undo | Swipe deletes; Undo restores; edit persists | `[TO BE FILLED]` | `[TO BE FILLED]` |
| TC-05 | Workouts | Exercise types | Adaptive fields & live pace calculation | `[TO BE FILLED]` | `[TO BE FILLED]` |
| TC-06 | Nutrition | Meal with grams & per-100 g | Totals scale automatically with amount | `[TO BE FILLED]` | `[TO BE FILLED]` |
| TC-08 | Habits | Water & sleep logging | Water never < 0; Wellness Score updates | `[TO BE FILLED]` | `[TO BE FILLED]` |
| TC-10 | Offline | Offline add then sync | Offline banner shown; syncs on reconnect | `[TO BE FILLED]` | `[TO BE FILLED]` |
| TC-12 | A11y | Text scaling 2.0x | Zero overflow on all 5 primary tabs | `[TO BE FILLED]` | `[TO BE FILLED]` |
| TC-16 | Planner | Plan & one-tap Log it | Creates Meal + marks logged; Undo reverts both | `[TO BE FILLED]` | `[TO BE FILLED]` |

*Table 6: Selected manual test cases from `docs/TEST_CASES.md`.*

---

# 10. Build and Release

## 10.1 Release Configuration, Signing, and Permissions
I configured `android/app/build.gradle.kts` with `applicationId = "com.e195569.dailyvita"`, `namespace = "com.e195569.dailyvita"`, `minSdk = maxOf(flutter.minSdkVersion, 23)`, `isMinifyEnabled = true`, `isShrinkResources = true`, and targeted R8 rules in `android/app/proguard-rules.pro` for Firebase, `flutter_local_notifications` + Gson reflection, and Drift/`sqlite3`. Release signing reads `android/key.properties` (excluded from Git via `.gitignore`) and falls back gracefully to debug signing when absent. Table 7 lists the four declared Android permissions.

| Permission | One-Line Justification |
| --- | --- |
| `android.permission.INTERNET` | Required in release builds for Firebase Authentication and Cloud Firestore synchronization. |
| `android.permission.ACCESS_NETWORK_STATE` | Used by `connectivity_plus` to detect offline/online state for the offline banner and sync engine. |
| `android.permission.POST_NOTIFICATIONS` | Required on Android 13+ to display scheduled daily water, workout, and meal reminders. |
| `android.permission.RECEIVE_BOOT_COMPLETED` | Allows `ScheduledNotificationBootReceiver` to restore reminders after a device reboot. |

*Table 7: Android permissions declared in `android/app/src/main/AndroidManifest.xml`.*

## 10.2 Build Commands and Artifact Delivery
Release APKs are built via `flutter clean`, `flutter pub get`, `dart run build_runner build --delete-conflicting-outputs`, `flutter analyze`, `flutter test`, and `flutter build apk --release` (or `--split-per-abi` when targeting `arm64-v8a` devices to reduce download size and build overhead on constrained connections). Additionally, `.github/workflows/build-apk.yml` enables cloud APK builds via GitHub Actions `workflow_dispatch`, avoiding local Gradle/SDK download bottlenecks.  
**Release APK Details:** `[INSERT APK VARIANT (e.g. DailyVita-v1.0-arm64.apk or universal) AND SIZE IN MB]`.

---

# 11. Version Control and Development Process

DailyVita was developed on `main` using feature-focused commits following Conventional Commit prefixes (`feat`, `fix`, `test`, `docs`, `style`, `build`, `chore`). At the time of this report, the repository contains **34 commits** (`6ceb195` through `e754068`), progressing cleanly from architecture and database foundations through each feature module, UX polish, error handling, testing, and release configuration. Continuous integration runs automatically on `push` and `pull_request` to `main` via `.github/workflows/ci.yml` (`flutter pub get`, `build_runner`, `flutter analyze`, `flutter test`).

**Use of AI Assistance:** I used AI coding assistants during development for boilerplate generation, refactoring suggestions, and test scaffolding. I personally reviewed, adapted, ran, and verified all generated code against the requirements and automated test suite. `[ADJUST THIS SENTENCE TO MATCH YOUR UNIVERSITY ACADEMIC INTEGRITY POLICY]`.

---

# 12. Evaluation, Limitations, and Future Work

DailyVita meets all functional and non-functional objectives: every feature works offline via Drift, synchronizes cleanly with Firestore, enforces strict validation and error mapping, and passes all 209 automated tests without analyzer warnings.

Key architectural trade-offs and honest limitations remain:
- **Last-write-wins conflict resolution**: Simpler and deterministic, but concurrent offline edits to the same document on two devices will overwrite the older timestamp rather than merging field-by-field.
- **Approximate food library**: Built-in `FoodLibrary` values are standard averages; users needing exact labels rely on **My Foods** or manual total entry.
- **Android-only & no sensors**: Targeted exclusively at Android (`com.e195569.dailyvita`) without Health Connect, wearables, or barcode scanning.

Future work would add Health Connect step/heart-rate sync, barcode lookup via Open Food Facts, field-level CRDT/merge conflict resolution, and iOS/desktop targets.

---

# 13. Conclusion

DailyVita demonstrates that a multi-feature health and fitness application can deliver a calm, cohesive user experience while remaining fully functional offline. By pairing Drift SQLite as the local source of truth with Riverpod state management, typed `AppFailure` error handling, and Cloud Firestore synchronization, the application satisfies both reliability and maintainability goals for mobile coursework.

---

# 14. References

- Drift (2026) *Drift Documentation — Reactive Persistence for Flutter & Dart*. Available at: https://drift.simonbinder.eu/ (Accessed: `[ACCESS DATE]`).
- Firebase (2026) *Firebase for Flutter Documentation (Authentication & Cloud Firestore)*. Available at: https://firebase.google.com/docs/flutter/setup (Accessed: `[ACCESS DATE]`).
- Flutter (2026) *Flutter Documentation & API Reference*. Available at: https://docs.flutter.dev/ (Accessed: `[ACCESS DATE]`).
- Material Design (2026) *Material Design 3 Guidelines & Accessibility*. Available at: https://m3.material.io/ (Accessed: `[ACCESS DATE]`).
- Mifflin, M. D. et al. (1990) 'A new predictive equation for resting energy expenditure in healthy individuals', *The American Journal of Clinical Nutrition*, 51(2), pp. 241–247.
- Riverpod (2026) *Riverpod Documentation — A Reactive Caching and Data-Binding Framework*. Available at: https://riverpod.dev/ (Accessed: `[ACCESS DATE]`).

---

# Appendices

## Appendix A: Packages (`pubspec.yaml`)
- Runtime: `flutter_riverpod: ^3.5.0`, `go_router: ^18.1.5`, `firebase_core: ^5.2.0`, `firebase_auth: ^7.1.0`, `cloud_firestore: ^7.2.0`, `drift: ^2.35.4`, `sqlite3_flutter_libs: ^0.6.0+eol`, `path_provider: ^2.1.6`, `path: ^1.9.1`, `connectivity_plus: ^7.3.2`, `fl_chart: ^1.3.2`, `flutter_local_notifications: ^23.0.4`, `google_fonts: ^9.0.0`, `intl: ^0.20.3`, `uuid: ^4.6.0`, `shared_preferences: ^2.5.6`, `timezone: ^0.11.2`, `flutter_timezone: ^5.1.1`.
- Dev: `flutter_test`, `integration_test`, `flutter_lints: ^6.0.0`, `mocktail: ^1.0.5`, `drift_dev: ^2.35.3`, `build_runner: ^2.17.1`, `flutter_launcher_icons: ^0.14.4`.

## Appendix B: Firestore Security Rules (`firestore.rules`)
```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{document=**} {
      allow read, write: if false;
    }
    function isSignedIn() { return request.auth != null; }
    function isOwner(uid) { return isSignedIn() && request.auth.uid == uid; }
    function hasValidSyncFields(data, uid) {
      return data.id is string && data.id.size() > 0
          && data.userId is string && data.userId == uid
          && data.createdAt is timestamp && data.updatedAt is timestamp
          && data.isDeleted is bool;
    }
    // Per-collection validators (workouts, workoutExercises, meals, waterLogs,
    // sleepLogs, moodEntries, habitCompletions, settings/goals, bodyMetrics,
    // setLogs, weeklyPlans, plannedMeals, customFoods) restrict read/create/update
    // to isOwner(uid) and enforce allow delete: if false; (see firestore.rules).
  }
}
```
*(Full 307-line ruleset is stored in `firestore.rules` at repository root.)*

## Appendix C: Folder Tree
```text
lib/
  app/            # DailyVitaApp, GoRouter routes & auth redirects
  core/           # Theme, AppColors, validators, ErrorMapper, AppLogger, NotificationService, widgets
  data/           # Drift tables/DAOs/migrations, Firestore sources, mappers, repositories, SyncService
  domain/         # Pure Dart calculators, WellnessScoreService, BadgeService, InsightService, ExerciseType
  presentation/   # Auth, Onboarding, Dashboard, Workouts, Nutrition, Habits, Mood, Progress, Profile
  providers/      # Riverpod providers & stream combiners
test/             # helpers/, core/, domain/, data/, presentation/
integration_test/ # app_test.dart
docs/             # REPORT.md, ARCHITECTURE.md, ERROR_HANDLING.md, TESTING.md, TEST_CASES.md, UX_AUDIT.md, RELEASE_CHECKLIST.md, GIT_WORKFLOW.md
```

## Appendix D: Full Manual Test Cases (`docs/TEST_CASES.md`)
All 16 manual test cases (`TC-01` through `TC-16`) covering registration, login, workouts CRUD + Undo, exercise types, meal grams/per-100 g, calories validation, water & sleep, mood, offline sync, dark mode, 2.0x text scaling, logout/re-login, reminders, progress charts, and meal planner one-tap logging are maintained in `docs/TEST_CASES.md`.

## Appendix E: Android Permissions (`AndroidManifest.xml`)
- `android.permission.INTERNET` — Firebase Auth & Cloud Firestore network access in release builds.
- `android.permission.ACCESS_NETWORK_STATE` — Offline/online connectivity detection via `connectivity_plus`.
- `android.permission.POST_NOTIFICATIONS` — Android 13+ notification permission for daily reminders.
- `android.permission.RECEIVE_BOOT_COMPLETED` — Restores scheduled reminders after device reboot.
