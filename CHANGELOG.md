# Changelog

## [v2.1.0] - 2026-12-08
### Added
- **Full Bilingual Support (English & Tiếng Việt)**: Complete English & Vietnamese translations across Dashboard, Fullscreen Virtual Screen Viewer, App Picker, and persistent WakeLock / per-screen notifications.
- **First-Launch Language Selector Dialog**: Prompts users to pick **English** or **Tiếng Việt** on first start, plus an instant `Lang: EN` / `Ngôn ngữ: VI` switcher chip on the top bar.
- **Hardened Release Pipeline**: Upgraded compile-time 256-bit string encryption (879 encrypted literals) + R8 Full-Mode Aggressive Obfuscation + runtime certificate verification.

## [v2.0.0] - 2026-12-08
### Added
- **Fullscreen Interactive Virtual Screen Viewer (`VirtualScreenActivity`)**: Instant switcher for Screens #1 / #2 / #3, aspect-accurate Tap & Swipe injection, direct Text + Enter bar, Back, App Picker, Move to Main Display (`Display #0`), and per-screen Stop.
- **Per-Screen Notification Architecture & Immortal WakeLock**: Master WakeLock notification with quick toggle + 1 dedicated notification per active virtual screen (1–3).
- **Hardened Release Build**: R8 Full-Mode Obfuscation, Compile-Time 256-bit String Encryption, and Runtime APK Signature Integrity Guard.

### Fixed
- Fixed Shizuku binder discovery & permission prompt by adding `moe.shizuku.manager.permission.API_V23` and `moe.shizuku.client.V3_SUPPORT`, plus automatic permission prompt trigger upon returning from Shizuku.
- Upgraded default virtual display resolution to `540×960@240dpi` and switched `dumpsys` parsing to pure Java for reliable Xiaomi HyperOS / MIUI / Android 14–16 compatibility.

## [v1.0.0] - 2026-12-08
- Initial release with 3x VirtualDisplay Daemon, PID/OOM Watchdog, ForegroundService + WakeLock + WifiLock, Local Presentation fallback, and MediaProjection fallback.
