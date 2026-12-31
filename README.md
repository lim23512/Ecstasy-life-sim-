# Ecstasy-life-sim-

## Build the Android app

Pushes to `main` build a debug APK with GitHub Actions. You can also start a
build from the **Actions → Build Android APK → Run workflow** page. Download
`app-debug.apk` from the completed run's artifact named
`ecstasy-life-sim-debug-apk`.

The app project is in `app/`. To build locally with Android SDK 35 installed,
run `./gradlew assembleDebug`.