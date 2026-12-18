# HTML-to-APK
После скачивание проще будет создать apk. 

## AI Builder Android APK

The unified Builder is available at `client/public/single.html`. The workflow in `.github/workflows/android-apk.yml` packages it into a Capacitor Android app, builds a debug APK, and uploads `app-debug.apk` as a GitHub Actions artifact.

To build manually, open **Actions → Build Android APK → Run workflow**. The APK can be downloaded from the completed workflow's **Artifacts** section.
