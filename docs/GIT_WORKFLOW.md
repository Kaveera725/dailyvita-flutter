# Git Workflow & Commit Conventions

## Branch Strategy
- **`main`**: Always deployable and passing `flutter analyze` and `flutter test`.
- **`feature/*`**: Feature or bug-fix branches created from `main` and merged back after all tests and analyzer checks pass.

## Commit Message Convention
Prefixes follow Conventional Commits:
- `feat`: New user-facing feature
- `fix`: Bug fix
- `test`: Unit, widget, or integration tests
- `docs`: Documentation updates
- `style`: UI/UX polish or formatting
- `build`: Release, Gradle, or CI configuration
- `chore`: Maintenance or tooling

### Examples from Project History
- `6ceb195 Add comprehensive architecture documentation`
- `d5662cd offline-first repositories and sync service`
- `87a07f8 Fixed the date & time picker bug in both Workout and Meal forms`
- `e72e8a3 fix: robust error handling and logging`
- `21d70f4 add comprehensive testing documentation, unit tests, and integration test suite`
- `e754068 signed release configuration`
