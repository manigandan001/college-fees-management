POLYTECHNIC FEES COLLECTION - ANDROID APK SOURCE

This package wraps your supplied HTML fee collection app in an Android WebView.
The app is offline/local-storage based. Student/payment data remains on the same
phone and is not synchronized with other devices.

Build without installing Android Studio (free):
1. Create/sign in to a GitHub account.
2. Create a NEW repository, for example: PolytechnicFeesCollection.
3. Upload all files and folders from this ZIP into the repository root.
   Make sure .github/workflows/build-apk.yml is included.
4. Open the repository's Actions tab.
5. Select "Build Android APK" and click "Run workflow" (or wait for the first push build).
6. Open the completed workflow run.
7. Under Artifacts, download "Polytechnic-Fees-Collection-APK".
8. Extract the downloaded ZIP. The APK is app-debug.apk.
9. Transfer app-debug.apk to your Android phone and install it.
   Android may ask you to allow installation from that file/browser app.

NOTES:
- This is a debug APK for personal/internal use, not a Play Store release.
- No paid service or Android Studio is required for this build route.
- Android 10 or later is required by this project.
- CSV exports are saved in the phone's Downloads folder.
- CSV import opens Android's file picker.
- The app uses the browser-style local database (WebView storage). Clearing app
  storage or uninstalling the app can remove its local records. Export backups.
- Multiple-device live sharing is NOT included in the supplied HTML. It requires
  Firebase or another cloud database, plus authentication and security rules.
