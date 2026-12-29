# Coach Ana TV APK Builder

This minimal Android TV WebView wrapper packages `https://sidblue.github.io/Colab/` into a standalone `.apk` with:
- Zero external browser dependency (no Downloader / TV Bro / Chrome required)
- Baked-in 320x180 Android TV Leanback banner (`tv_banner.png`)
- Auto-enabled Coach Ana TV/D-pad mode (`ShieldTV` user-agent tag)

## How to build your APK (no Android Studio needed)
1. Create a new GitHub repository (e.g. `coach-ana-tv-apk`) and upload all files from this ZIP (keeping the folder structure, including `.github/workflows/build-apk.yml`).
2. Replace `app/src/main/res/drawable-xhdpi/tv_banner.png` with your preferred 320x180 Coach Ana banner PNG if desired (a placeholder is already included so the build passes immediately).
3. Replace `app/src/main/res/mipmap-xxxhdpi/ic_launcher.png` with your 512x512 icon if desired.
4. Go to the **Actions** tab in your GitHub repository -> click **Build Coach Ana TV APK** -> **Run workflow**.
5. Once finished (~2 minutes), download `coach-ana-tv-apk` from **Artifacts** and unzip to get `app-release.apk`.
