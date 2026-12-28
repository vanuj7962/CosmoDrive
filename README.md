# CosmoDrive — Free Telegram Cloud Storage App

**Download:** https://vanuj7962.github.io/CosmoDrive/ · Android, Windows, macOS & Linux

Your own free cloud drive, stored in a private Telegram channel. CosmoDrive turns your Telegram account into cloud storage and automatic file backup — an open-source Google Drive alternative with no server and no subscription.

CosmoDrive backs up and browses your files using a private Telegram
channel on your own account. There is no CosmoDrive server and no extra
account to create. One codebase ships Android and Windows, Linux and macOS
desktop apps, all browsing the same drive.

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

CosmoDrive is a modified version of
[TeleDrive](https://github.com/Mahmud0808/TeleDrive) by Mahmud0808, used
under the Apache License 2.0. See `LICENSE` and `NOTICE`.
