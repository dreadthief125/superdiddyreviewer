# APHG Units 1–4 Flashcards — Android project

This Android Studio project wraps the existing offline flashcard app in a native Android WebView and schedules local notifications for spaced-repetition reviews.

## Included
- The original Units 1–4 flashcard content and lessons.
- The original review intervals: Again 10 min, Hard 15 min, Good 30 min, Easy 1 hour.
- Offline operation; no account or server is required.
- A local Android notification scheduled whenever a card is rated in spaced-repetition mode.
- WorkManager keeps scheduled reminders across app restarts and device reboots.

## Build an APK
1. Install Android Studio on a computer.
2. Open this folder (`APHG_Android_Project`) in Android Studio.
3. Let Android Studio sync Gradle and install the Android SDK 35 platform if prompted.
4. Choose **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. Android Studio will show the generated APK location (normally `app/build/outputs/apk/debug/app-debug.apk`).
6. Transfer that APK to your Android phone and install it. Android may ask you to allow installation from that source.
7. Allow notifications when the app asks.

## Notification behavior
A notification is scheduled when you choose Again, Hard, Good, or Easy in Spaced repetition mode. Android may delay background work slightly to save battery, so reminders are approximate rather than guaranteed to fire at the exact second. Notification permission must be allowed in Android settings.

## Notes
- Flashcard progress remains in the app's local WebView storage on that device.
- Uninstalling the app or clearing its storage can erase saved progress and pending work.
- The project is source code, not a precompiled APK. It needs Android Studio/Android SDK to compile.
