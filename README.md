# Namma Haadi Android App

Native Kotlin Android MVP for the Namma Haadi village path reporting app described in `READNE.md`.

## What is included

- Kotlin Android project using Gradle Kotlin DSL.
- Jetpack Compose UI and Navigation.
- Splash screen with branded trail logo and progress animation.
- OTP/register flow with Indian mobile number validation.
- Home dashboard with quick actions, nearby paths, alerts, and contribution stats.
- Map-style screen with simulated path polylines so the app runs without a Google Maps API key.
- Add Shortcut flow with recording and details states.
- Update Path Status flow with Dry, Muddy, and Flooded condition cards.
- Alerts, Leaderboard, and Profile screens.
- Repository boundary with local mock data, ready to replace with Firebase Auth, Firestore, FCM, and Maps.

## Open in Android Studio

1. Open this folder in Android Studio:

   `C:\Users\megha\Documents\Codex\2026-05-16\files-mentioned-by-the-user-readne`

2. Let Android Studio sync Gradle.

3. Run the `app` configuration on an emulator or Android device.

## Backend integration notes

This project intentionally runs without Firebase or Google Maps credentials. To connect the real services from the spec:

1. Add `google-services.json` under `app/`.
2. Add the Google Services plugin and Firebase BoM to `app/build.gradle.kts`.
3. Replace `NammaRepository` with Firebase Auth, Firestore, Storage, and FCM implementations.
4. Replace `SimulatedMap` with Google Maps Compose or a `SupportMapFragment` interop screen.
5. Add Maps API key handling through `local.properties` or CI secrets.

The current UI and data models are structured so these services can be swapped in without rewriting the screen flow.
