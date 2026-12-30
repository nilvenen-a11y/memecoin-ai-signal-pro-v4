# Memecoin AI Signal Pro — Android companion app

This is a native Kotlin + Jetpack Compose Android client for the read-only signal API in the backend project.

## Build APK

Open this directory in Android Studio (recent version with Android SDK 35), sync Gradle, then run:
```bash
gradle :android:app:assembleDebug
```
APK output:
`android/app/build/outputs/apk/debug/app-debug.apk`

This workspace does not contain Android SDK/Gradle, so a compiled APK cannot be generated in this environment. A GitHub Actions workflow is included to build and upload the APK artifact after the project is pushed to GitHub and the workflow is run.

## Connect

1. Deploy the backend and its read-only API behind HTTPS.
2. Set `SIGNAL_API_TOKEN` on the server.
3. In the app Settings, enter the HTTPS base URL and the same bearer token.
4. Tap Connect. The app refreshes every 30 seconds.

The token is held in app memory only; it is not persisted to disk. Use a unique, high-entropy token. Never use HTTP for a public deployment.

## Safety

The Android app only performs GET requests to read-only signal endpoints. It has no order, wallet, account, or position execution UI or client methods.
