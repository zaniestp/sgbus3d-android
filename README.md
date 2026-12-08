# SGBus3D for Android

The Android app for **[SG Bus Map](https://zaniestp.github.io/sg-bus-map/)** (SGBus3D) – live 3D Singapore buses, MRT/LRT and journey planning.

It's a *Trusted Web Activity*: a small Android wrapper that opens the web app full screen. The app itself always comes live from GitHub Pages, so new app versions arrive automatically – you only need a new APK when the icon, name or wrapper settings change.

## Install on your phone (sideload)

1. On your Android phone, open this repo's **[Releases](../../releases)** page and download the newest **SGBus3D-x.y.z.apk**.
2. Open the downloaded file (from the notification or the **Files / Downloads** app).
3. The first time, Android asks to allow **Install unknown apps** for your browser or Files app – tap **Settings**, turn it **on**, then go back.
4. Tap **Install**, then **Open**. SGBus3D appears in your app drawer.
5. To update later: install the newer APK over the old one – your saved stops and settings stay.

Needs Android 7 or later and Google Chrome (or another browser that supports Trusted Web Activities). Play Protect may warn that the app isn't from the Play Store – tap **More details › Install anyway**.

> Access codes for live bus times: ask **zaniestp** on GitHub, same as the web app.

## Building a new APK (for zaniestp)

- **Actions › Build APK › Run workflow** (optionally type a version name such as `1.0.1`), or push a tag like `v1.0.1`.
- GitHub builds and signs it and publishes it on **Releases** (also kept under the run's *Artifacts*).
- Signing uses the repository secrets **KEYSTORE_B64** and **KEYSTORE_PASSWORD** (key alias `sgbus3d`). Keep the backup of the key file safe – every update must be signed with the same key.

## Full screen (no address bar)

Android checks `https://zaniestp.github.io/.well-known/assetlinks.json` (in the `zaniestp.github.io` repo) for this app's package name `io.github.zaniestp.sgbus3d` and key fingerprint. If that file is missing or wrong, the app still works but shows a thin address bar at the top.

## Files

- `twa-manifest.json` – the wrapper settings (Bubblewrap format: name, colours, start URL, icons).
- `app/` – the Android project generated from it; `.github/workflows/build-apk.yml` – the build.
