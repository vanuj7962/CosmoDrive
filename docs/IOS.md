# iOS status

CosmoDrive does not have an iOS build yet. The upstream codebase targets
Android and desktop (Windows, Linux, macOS) with Kotlin Multiplatform and
Compose; there is no iOS target, no iOS TDLib integration, and no Xcode
project in this repository.

An iOS version needs, in order:

1. iOS targets (`iosArm64`, `iosSimulatorArm64`) in the shared and UI modules,
   with `expect`/`actual` implementations for storage, crypto, transfers and
   platform services that are currently Android/desktop only.
2. TDLib for iOS (official tdlib iOS build) wired through Kotlin/Native
   cinterop, replacing the Android/desktop Telegram clients.
3. An Xcode app shell, signing with an Apple Developer account, and
   TestFlight/App Store review. Background backup on iOS is limited by
   BGTaskScheduler, so auto-backup behaviour will differ from Android.

Until that work is done, iPhone/iPad users can use Telegram itself to access
the private storage channel.
