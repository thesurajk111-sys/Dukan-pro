# Dukan Pro Android project

This is an Android Studio project that packages the supplied Dukan Pro Browser HTML inside an Android WebView.

## Build an APK
1. Install Android Studio on a Windows/Mac/Linux computer.
2. Open Android Studio > Open, then select this `DukanProAndroid` folder.
3. Allow Gradle sync and install the Android SDK Platform 35 if prompted.
4. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
5. Android Studio will show the generated APK location (usually `app/build/outputs/apk/debug/app-debug.apk`).

## Notes
- The HTML is bundled locally; normal shop use does not require internet.
- WebView DOM storage is enabled so the app can store its data locally on this device.
- Camera permission is requested for barcode scanning when supported by the device's WebView.
- Backup restore file selection is wired through Android's file picker.
- Browser-local username/password accounts are not server-secure. Do not use this build as a secure multi-device staff/authentication system.
- Data stored inside the app is separate from the Chrome browser's local storage. Export a backup from the old browser app and restore it in the Android app if needed.
- Test bill printing/sharing and CSV/JSON download behavior on the target phone; WebView download handling can differ by Android version.
