# Overlay Permission

A minimal Android app that opens the system settings page where the user can
grant or revoke this app's “Display over other apps” permission. Android
requires the user to grant this special access in Settings; the app cannot
enable it silently.

Build a debug APK with `gradle assembleDebug`. The APK is written to
`app/build/outputs/apk/debug/app-debug.apk`. A prebuilt debug APK is also
included at `artifacts/overlay-permission-debug.apk`.
