# God's Eye Android wrapper

This Android Studio project packages the uploaded single-file God's Eye web app inside an Android WebView. It enables JavaScript, DOM storage (for localStorage), internet access for optional Google Apps Script sync, and the Android file picker for JSON/CSV imports.

## Build

Open this `android-wrapper` directory in Android Studio and build **Build > Build Bundle(s) / APK(s) > Build APK(s)**, or run:

```bash
gradle assembleDebug
```

The APK is created at `app/build/outputs/apk/debug/app-debug.apk`.
