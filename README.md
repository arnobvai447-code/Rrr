# Lumen Android app

The app project is in `project.zip`. It requests the Android “Display over
other apps” access when the floating panel is first launched. After access is
granted in Settings, the app automatically starts the panel when you return.

The GitHub Actions workflow in `.github/workflows/build.yml` builds the debug
APK and uploads it as the `apk` workflow artifact.
