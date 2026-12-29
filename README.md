# CosmoDrive by vanuj7962 — Free Telegram Cloud Storage App

**Website:** [CosmoDrive by vanuj7962](https://vanuj7962.github.io/CosmoDrive/) · **Latest release:** [Download CosmoDrive](https://github.com/vanuj7962/CosmoDrive/releases/latest) · Android, Windows, macOS & Linux

Your own free cloud drive, stored in a private Telegram channel. CosmoDrive turns your Telegram account into cloud storage and automatic file backup — an open-source Google Drive alternative with no server and no subscription.

CosmoDrive backs up and browses your files using a private Telegram
channel on your own account. There is no CosmoDrive server and no extra
account to create. One codebase ships Android and Windows, Linux and macOS
desktop apps, all browsing the same drive.

## Download

### Android

- [Modern phones (arm64)](https://github.com/vanuj7962/CosmoDrive/releases/download/v1.8.2/CosmoDrive-1.8.2-Android-arm64-modern-phones.apk) — recommended for most phones
- [Old phones (arm)](https://github.com/vanuj7962/CosmoDrive/releases/download/v1.8.2/CosmoDrive-1.8.2-Android-arm-old-phones.apk)
- [Universal — all phones](https://github.com/vanuj7962/CosmoDrive/releases/download/v1.8.2/CosmoDrive-1.8.2-Android-universal-all-phones.apk) — larger, but works if you are unsure which one to pick

1. Download the APK for your phone using one of the links above.
2. Open the downloaded file. If Android asks, allow installing unknown apps for your browser or file manager.
3. Tap **Install**, then open CosmoDrive.

### Windows

- [Windows installer (.exe)](https://github.com/vanuj7962/CosmoDrive/releases/download/v1.8.2/CosmoDrive-1.8.2.exe)
- [Windows installer (.msi)](https://github.com/vanuj7962/CosmoDrive/releases/download/v1.8.2/CosmoDrive-1.8.2.msi)

1. Download the `.exe` (or `.msi`) installer.
2. Run the downloaded file and follow the installer.
3. If Windows SmartScreen is shown, click **More info**, then **Run anyway**.

### macOS

- [macOS disk image (.dmg)](https://github.com/vanuj7962/CosmoDrive/releases/download/v1.8.2/CosmoDrive-1.8.1.dmg)

1. Download and open the `.dmg` file.
2. Drag **CosmoDrive** into the **Applications** folder.
3. Open CosmoDrive from Applications. If macOS blocks it the first time, right-click (or Control-click) the app and choose **Open**, then confirm.

### Linux

- [AppImage (x86_64)](https://github.com/vanuj7962/CosmoDrive/releases/download/v1.8.2/CosmoDrive-1.8.2-x86_64.AppImage) — works on most distributions
- [Debian package (.deb)](https://github.com/vanuj7962/CosmoDrive/releases/download/v1.8.2/cosmodrive_1.8.2_amd64.deb) — Ubuntu / Debian
- [RPM package (.rpm)](https://github.com/vanuj7962/CosmoDrive/releases/download/v1.8.2/cosmodrive-1.8.2.x86_64.rpm) — Fedora and other RPM-based distributions

- **AppImage:** download it, make it executable with `chmod +x CosmoDrive-1.8.2-x86_64.AppImage`, then double-click it to run.
- **Ubuntu / Debian (.deb):** double-click the downloaded `.deb`, or install it from a terminal with `sudo apt install ./cosmodrive_1.8.2_amd64.deb`.
- **Fedora (.rpm):** double-click the downloaded `.rpm`, or install it from a terminal with `sudo dnf install ./cosmodrive-1.8.2.x86_64.rpm`.

## Features

- Automatic folder backup with schedules and exclusion patterns
- No practical file-size limit: large files are split and rejoined
- Optional AES-256-GCM encryption for files, names and the folder tree
- Folders, favourites, trash, search, streaming and previews
- Multiple drives (separate private channels) on one Telegram account

## Requirements

- Android 8.0+, 64-bit Windows 10+, Linux x86_64, or macOS on Apple Silicon
- A Telegram account
- Your own free Telegram API credentials (`api_id` / `api_hash`) from
  my.telegram.org under *API development tools*

## Build

```bash
./gradlew :android:installDebug   # Android
./gradlew :desktop:run            # Windows, Linux and macOS desktop
./gradlew :desktop:packageMsi     # Windows installer
./gradlew :desktop:packageDmg     # macOS disk image
```

## Before publishing

- Point `AppLinks.REPOSITORY` and the update-check URL at the CosmoDrive
  repository.
- Replace the placeholder Debian maintainer email in `desktop/build.gradle.kts`.
- Sign Android builds with your own keystore and desktop builds with your own
  certificates.

## Licence and attribution

CosmoDrive is used under the Apache License 2.0. See `LICENSE` and `NOTICE`.
