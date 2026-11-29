# AUIC Student Portal — Android WebView app

Android wrapper for https://auic.alexu.edu.eg/.

## Features
- Loads the live AUIC portal inside the app.
- WebView's persistent default cache is enabled to reuse cached resources on later visits.
- JavaScript and DOM storage enabled.
- Pull down from the very top twice within 2.5 seconds to reload the current page.
- Android's own Back button/gesture navigates back through website history; no extra navigation buttons.
- External websites open in the device browser.
- Horizontal page-loading indicator.

## Build
1. Open this folder in Android Studio.
2. Install Android SDK Platform 35 and allow Gradle sync.
3. Choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. APK output: `app/build/outputs/apk/debug/app-debug.apk`.

## Notes
- This is a live website wrapper, not an offline copy. Internet is required.
- Cache behavior is controlled partly by the website's HTTP cache headers; pages or resources marked non-cacheable may still be fetched again.
- The double-pull gesture is recognized only when the WebView is already at the very top.
- Android system Back navigation is retained.
- Unofficial app; not affiliated with Alexandria University.
