TACTICAL FITNESS — ANDROID APK PROJECT

This is a native Android app project. The interactive workout tracker is bundled inside the app. It launches as its own app (not Chrome), works offline, and stores workout logs locally on this phone. It does not currently sync logs to the cloud.

BUILD THE APK WITHOUT ANDROID STUDIO
1. Upload the CONTENTS of this project folder to the root of your existing GitHub repository, replacing the old website files. Make sure the hidden .github/workflows/build-apk.yml file is included.
2. Open the repository's Actions tab.
3. Select “Build Tactical Fitness APK”. If prompted, enable GitHub Actions, then choose Run workflow. A push to main also starts a build.
4. Wait for the workflow to finish successfully. Open the run and find Artifacts.
5. Download “Tactical-Fitness-Android” and extract it. Inside is app-debug.apk.
6. Tap app-debug.apk on your Samsung. If prompted, allow My Files (or your browser) to install unknown apps, then install.
7. Open Tactical Fitness from the app drawer. You can add its icon to the home screen.

This is a debug APK for personal use, not a Play Store release. GitHub Actions artifact availability depends on your account/repository settings.
