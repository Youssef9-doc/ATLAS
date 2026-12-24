ATLAS Android Project — v1.0 (starter build project)
======================================================

This package wraps the current ATLAS Arabic offline-first prototype in a minimal Android WebView app.

Important status:
- This is Android source code, NOT an APK.
- An APK has NOT yet been built, installed, signed for release, or tested on a Samsung Galaxy A16.
- The app currently bundles the prototype HTML in app/src/main/assets/index.html.
- App data currently uses WebView localStorage. It is not yet a native database or a robust Android backup system.
- This first Android wrapper is a starter build; it does not yet implement native notifications, native backup, or a production release signing key.

Build in GitHub Actions (cloud build):
1. Create a new GitHub repository named ATLAS.
2. Extract this ZIP, then upload all files and folders inside it to the repository root (including the hidden .github folder).
3. Open the repository's Actions tab.
4. Select "Build ATLAS APK".
5. Tap "Run workflow" (or wait for the first push build).
6. When the run completes successfully, open the run and download the artifact named "ATLAS-debug-APK".
7. Extract the downloaded artifact ZIP. It contains app-debug.apk.
8. Transfer app-debug.apk to the Android phone and install it. Android may ask permission to install unknown apps for the browser/file manager used.

If the build fails, share the error log so it can be corrected.

Technical setup:
- Package: com.atlas.fit
- minSdk: 23
- target/compile SDK: 35
- Android Gradle Plugin: 8.7.3
- Gradle: 8.9
- Java: 17
