# Target-Apk — Legalstaan Mega Build

This repository hosts the **Legalstaan Mega v1.22.0** Android app — a unified ed-tech experience built on the Legalstaan core, with feature additions inspired by RostrumLegal, Arivihan, and BYJU's Exam Prep. Maintained for IDIA-aligned legal-education outreach.

## Layout

| Path | Purpose |
|------|---------|
| `Legalstaan-Mega-v1.22.0.apk` | Signed release APK — install on any Android 6.0+ device |
| `Legalstaan-source/` | Full Android Studio project source (Gradle 9.4.1, AGP 8.13.2, JDK 17+) |
| `Arivihan.apk`, `BYJU's Exam Prep.apk`, `RostrumLegal (1).apk` | Reference APKs (originals, unmodified) used for feature inspiration |

## What's in v1.22.0 (mega-merge release)

The Legalstaan core (Drive video streaming, Gemini AI chat, Jitsi/YouTube/Meet live classes, faculty DM, Google Sign-In, light-rain themed UI) gets these additions:

1. **Native Question Bank** — timer, sectional scoring, detailed solutions for every question. 4 starter test sets across CLAT Legal Reasoning, IPR, Constitutional Law, and Legal Aptitude (~57 questions total).
2. **PDF Notes Viewer** — local rendering via `PdfRenderer` for assets/URLs, WebView fallback for Drive previews, page bookmarking via SharedPreferences.
3. **Streak + XP gamification** — daily streak counter, XP per correct answer (+ perfect-score bonus), level progression, mirrored to Firestore `leaderboard/{uid}`.
4. **Live leaderboard** — top 50 aspirants by XP, ranked with gold/silver/bronze styling for top 3.
5. **Global search** — incremental in-memory search across subjects, lectures, study materials, mock test sets, and faculty.
6. **FCM live-class notifications** — `LegalstaanFcmService` subscribes to `live_classes` topic at app start; faculty can broadcast via Firebase Console / Cloud Functions.

All new screens declared in `AndroidManifest.xml` and accessible from the home tab (3rd row of nav cards + search icon in the welcome header).

## Building from source

```bash
cd Legalstaan-source
./gradlew assembleRelease    # produces app/build/outputs/apk/release/app-release.apk
```

**You must supply two files locally** (excluded from this repo for security):

1. `Legalstaan-source/app/google-services.json`
   Download from Firebase Console → Project Settings → Your Apps → `com.legalstaan.app`. SHA-1 fingerprint of your signing key must be registered there or Google Sign-In returns DEVELOPER_ERROR (status 10).

2. `Legalstaan-source/app/release-key.jks`
   Generate with:
   ```bash
   keytool -genkey -v -keystore release-key.jks -keyalg RSA -keysize 2048 \
           -validity 10000 -alias release-key
   ```
   Update the password in `app/build.gradle` `signingConfigs.release` to match.

## Architecture (high level)

- `LegalstaanApp` — Application class, applies theme + subscribes to FCM topic
- `SplashActivity` → `LoginActivity` (Google Sign-In) → `MainActivity` (5 tabs)
- `HomeFragment` — landing screen, surfaces all major features
- `QuestionBankActivity` → `QuestionRunnerActivity` → `QuestionResultActivity` — native quiz flow
- `PdfNotesActivity` — PDF viewer, three source modes (asset / URL / Drive ID)
- `LeaderboardActivity` — Firestore-backed XP leaderboard
- `SearchActivity` — global content search
- `StreakManager` — singleton, SharedPreferences-backed, mirrors to Firestore on each test
- `LegalstaanFcmService` — Firebase Cloud Messaging service for push notifications

## Permissions used

`INTERNET`, `ACCESS_NETWORK_STATE`, `CAMERA`, `RECORD_AUDIO`, `READ_MEDIA_IMAGES` (API 33+), `READ_EXTERNAL_STORAGE` (≤32), `POST_NOTIFICATIONS` (API 33+).

## License & content

All code is original to this project. Reference APKs are bundled for comparative reference under fair-use research conventions; their contents are unmodified and remain the IP of their respective owners. Legalstaan source code released under the MIT License — see source headers.

---

Built for IDIA-aligned outreach. Aspirants of all backgrounds welcome.
