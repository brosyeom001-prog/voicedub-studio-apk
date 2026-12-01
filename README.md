# VoiceDub Studio — Android APK Build Package

## Included Files
- `package.json` — Capacitor Android dependencies
- `capacitor.config.json` — App ID (`com.yeombros.voicedub`) and `www` web root
- `.github/workflows/build-apk.yml` — GitHub Actions workflow that builds `app-debug.apk` automatically
- `www/index.html` — VoiceDub Studio app
- `www/sw.js` — Service worker (`voicedub-v15`)
- `www/manifest.json` — Web manifest

## How to Build the APK on GitHub
1. Upload all extracted files from this ZIP into a GitHub repository (keeping the `.github/workflows/` and `www/` folder paths intact).
2. Open your repository's **Actions** tab on GitHub.
3. Select **Build VoiceDub Studio APK** and click **Run workflow** (or push to `main`).
4. Once finished, download **VoiceDub-Studio-APK** from **Artifacts** at the bottom of the workflow run, extract `app-debug.apk`, and install it on Android.
5. Open **Settings (⚙)** inside the app, enter your `https://` Edge TTS voice server link, and tap **Test voice server**.
