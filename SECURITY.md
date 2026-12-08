# Security & Public Firebase Configuration

## Public Client Config vs. Secrets
`firebase.json`, `firestore.rules`, `firestore.indexes.json`, `android/app/google-services.json`, and `lib/firebase_options.dart` are intentionally committed so the project can be built and run directly after cloning.

These files contain **public Firebase client identifiers** (API key, project ID, app ID), not server secrets or admin credentials.

## Data Protection
User health data is protected server-side by [firestore.rules](firestore.rules), which enforces:
- Authentication required for every read and write (`request.auth != null`)
- Strict per-user ownership (`request.auth.uid == uid`) under `/users/{uid}/**`
- Field-level type and range validation on every collection (workouts, exercises, set logs, meals, planned meals, custom foods, water logs, sleep logs, mood entries, habit completions, goals, body metrics, and weekly plans)
- Hard deletes disabled in Firestore (`allow delete: if false;`) in favor of soft deletes (`isDeleted: true`)

## Release Signing Secrets
Release signing files (`android/key.properties`, `*.jks`, `*.keystore`) are excluded via [.gitignore](.gitignore) and must never be committed. Use [android/key.properties.example](android/key.properties.example) as a local template.
