# Changelog

## [v2.8.5] - 2026-12-28
### OriginOS Anti-Kill & MediaTek Dimensity Hardware Optimization
- **Fixed OriginOS (vivo / iQOO) App & Game Background Kills**: Automatically runs the UID-2000 daemon in a non-blocking detached `setsid` session on OriginOS (with instant fallback to managed process), adds a self-guard watchdog that unfreezes or revives `GuardForegroundService` (`ACTION_REATTACH`) if `com.vivo.pem` / `com.vivo.rms` / `com.vivo.sps` kills it in the background, preserves active virtual displays without restarting games, whitelists `moe.shizuku.privileged.api` + `START_FOREGROUND_SERVICES_FROM_BACKGROUND` / `AUTO_START` / `BOOT_COMPLETED`, shortens the OriginOS keep-alive pulse to 60s, and adds a 1-tap **`OriginOS BG ⚙`** shortcut to vivo/iQOO Autostart & High Background Power settings.
- **Strict User Force-Stop Compliance**: Inspects Android 11+ `ApplicationExitInfo` (`REASON_USER_REQUESTED` / `REASON_USER_STOPPED`) on launch and `stopped=true` inside the daemon so explicitly Force-Stopping TriGuard always stops all virtual displays cleanly and reopens in `STANDBY`.
- **MediaTek Dimensity 7360 & Flagship 9200–9500 Engine**: Added hardware SoC detection (`MT6878` Dimensity 7360, `MT6985` 9200/9200+, `MT6989` 9300/9300+, `MT6991` 9400/9400+/9400e, `MT6993` 9500/9500s) with dedicated MediaTek Codec2 VPU selection (`c2.mtk.hevc.*` on 9200–9500 flagships; low-latency 45 FPS `c2.mtk.avc.*` on Dimensity 7360), `CBR` + `1s I-frame` + `KEY_LATENCY=0` + `KEY_PRIORITY=0` tuning to prevent `c2.mtk` encoder queue congestion, and `HardwareBuffer.isSupported()` Mali/Immortalis `RGBA_8888` idle sinks to prevent MediaTek AFBC/gralloc buffer crashes.
- **Instant Sub-Second Virtual Display Startup (`PONG 286`)**: Offloaded `applyWhitelistsForPackage` and `applyPhantomProcessFix` onto an asynchronous background shell worker (`TriGuard-BgShell`), skipped unnecessary `cmd game reset` calls in Normal FPS mode, and deduplicated concurrent daemon orchestration calls so virtual displays spin up immediately even with multiple slots configured.

## [v2.8.3] - 2026-12-11
### Keep-Alive, Stability & Touch Fixes
- **Anti-Freeze & OEM Quick-Startup Protection (ColorOS / RealmeUI / HyperOS / OneUI / Android 12–17)**: Disabled Android's Cached App Freezer (`cached_apps_freezer disabled` + `use_freezer false`), added full per-app exemptions (`SYSTEM_EXEMPT_FROM_POWER_RESTRICTIONS`, `SYSTEM_EXEMPT_FROM_HIBERNATION`, `START_FOREGROUND`, `tempwhitelist`, `cmd activity set-inactive false`, `cmd app_hibernation set-state false`, `oplus_app_quick_start 0`), and added a lightweight 90s keep-alive pulse so OEM freezers never suspend AFK games after 10+ minutes.
- **Frozen / Render-Stall Auto-Heal Watchdog**: Added pure-Java `/proc/<pid>/stat` + `/proc/<pid>/wchan` freezer/zombie detection and live frame-heartbeat monitoring (`lastRenderedFrameMs`) — automatically unfreezing or cleanly force-restarting deadlocked/black-screen processes onto their dedicated `Display #ID` (including smart force-heal when tapping **Relaunch** on a stalled screen).
- **Safe FPS Limiter (Fixed Game Viewport Corruption & OEM Battery Freeze)**: Removed `--downscale` and `cmd game mode battery` / `game_overlay` triggers that caused Roblox viewport distortion and OEM Game Space background freezing; keeps Game Mode in `standard` while throttling FPS cleanly via `Surface.setFrameRate`, `VirtualDisplayConfig`, and `cmd game set --fps` (automatically cleaning up any leftover overrides from earlier versions).
- **Fixed Unresponsive Touch After Screen Off / Unlock**: Wakes virtual display power (`requestDisplayPowerOn`) immediately on viewer open and after sleep, resets stale touch state on input channel reconnect, verifies `InputManager.injectInputEvent` return status with automatic wake-and-retry, and automatically reconnects & retries the first `ACTION_DOWN` packet if the input socket dropped during screen-off.
- **Snapdragon 8 Elite Low-FPS VPU Stability & 3-Tier Video Auto-Fallback**: Clamped `KEY_OPERATING_RATE ≥ 30` so Qualcomm QTI VPU never stalls at `5–10 FPS` caps, expanded idle buffer headroom (`4` buffers), and added automatic 3-tier stream fallback (**Hardware HEVC → Hardware H.264 → Binary JPEG**) if a decoder produces zero frames.
- **Resilient Background Polling & Daemon Upgrade (`PONG 284`)**: Tuned background polling (`8s` screen on / `12s` screen off) with a `60s` WakeLock heartbeat guard against OEM Doze jitter, and automatically upgrades older daemons upon install.

## [v2.8.0] - 2026-12-09
### Added & Optimized
- **Zero-Copy Hardware HEVC / H.264 60 FPS Live Viewer (`MediaCodec` + `TextureView`)**: Upgraded live virtual screen viewing from CPU JPEG encoding to a scrcpy-style zero-copy hardware video pipeline (`VirtualDisplay` → `MediaCodec COLOR_FormatSurface` → TCP → Hardware Decoder → GPU `TextureView` with hardware `Matrix` auto-rotation & 1:1 touch mapping), with seamless automatic JPEG fallback on legacy devices and instant return to the zero-readback `ImageFormat.PRIVATE` idle sink on viewer close.
- **Snapdragon Flagship Hardware Engine (`8 Gen 2`, `8 Gen 3`, `8s Gen 4`, `8 Elite`, `8 Gen 5`, `8 Elite Gen 5`)**: Added SoC capability detection prioritizing Qualcomm's dedicated Codec2 VPU (`c2.qti.hevc.*` / `c2.qti.avc.*`), hardware **HEVC (H.265)** (~35% lower bandwidth and cooler VPU thermals), exact `KEY_OPERATING_RATE` + `VBR` + `0 B-frames` + QTI low-latency decoding (`vendor.qti-ext-dec-low-latency.enable`), efficiency-core thread pinning (`THREAD_PRIORITY_BACKGROUND`) for background daemon/watchdog workers so Oryon/Cortex-X Prime cores stay asleep, and adaptive **LTPO 120Hz/144Hz** display refresh-rate matching while viewing.
- **Android 16 & Android 17 (API 36–37) Hardening**: Added `VirtualDisplayConfig.setHomeSupported(false)` reflection handling and `--windowingMode 1` (`FULLSCREEN`) launch enforcement (with safe fallback) so Android 16/17 Desktop Windowing never shrinks virtual-display games into floating windows.
- **Live Thermal HAL Monitoring & Adaptive Protection**: Displays detected SoC + live Thermal HAL status (`❄️ Cool` / `🌡️ Warm` / `🔥 Hot`) on the Dashboard and automatically trims live bitrate/FPS and stretches periodic watchdog verification when elevated device heat (`SEVERE`+) is detected.
- **16px-Aligned Resolution Presets (`272×480`, `368×640`, `544×960`, `720×1280`) & Auto Daemon Upgrade (`PONG 281`)**: Eliminates stride padding and GPU resampling for sharper hardware video and automatically refreshes older `v2.7.x` daemons.

## [v2.7.0] - 2026-12-09
### Performance, Thermal & Battery Optimization
- **Zero-Readback Idle Surface Swapping**: Automatically hot-swaps each virtual display's surface to a GPU-only opaque sink (`ImageFormat.PRIVATE` + `HardwareBuffer.USAGE_GPU_SAMPLED_IMAGE`) whenever the fullscreen viewer is closed and dashboard previews are inactive — eliminating continuous GPU→CPU detiling/readback, Bitmap copying, and background JPEG compression while keeping all AFK games active in `STATE_ON / TOP`.
- **Multi-Layer FPS Limiter + Battery Game Mode + GPU Render Downscale**: Upgraded live FPS limiting with `Surface.setFrameRate(..., CHANGE_FRAME_RATE_ALWAYS)` (Android 12+), `device_config put game_overlay`, and `cmd game set --mode battery --fps --downscale` — automatically pairing **`0.7×`** GPU render downscaling at `15 FPS` and **`0.5×`** at `10 / 5 FPS` for cooler temperatures and longer battery life, with full automatic cleanup on reset, stop, or move to main display.
- **Ultra-Cool Resolution Preset (`270×480`) & Lighter Default (`360×640`)**: Added a fixed `270×480@120dpi (Cool)` preset (4× fewer pixels than `540×960`) and updated the default resolution to `360×640@160dpi` without disruptive live resizing.
- **Ultra-Light Pure-Java Watchdog**: Removed the forced 4-second `dumpsys activity activities` + `pidof` loop under Wake Lock. Now respects user intervals (`5s / 10s / 15s / 30s / 60s`, default `15s`), reads `/proc/<pid>/cmdline` + `oom_score_adj` directly in Java (0 shell forks in steady state), filters `dumpsys` lazily only when needed or on a 60s sanity check, and spaces whitelist refreshes to 15 minutes.
- **Adaptive Background Service & Cool Defaults**: Slows TCP status polling to `10s` (background screen on) / `15s` (screen off) with a `35s` daemon heartbeat guard, caches app labels and diffs notification content (zero redundant `NotificationManager.notify` IPCs while steady), and sets **Dashboard Mini Previews** and **Wi-Fi Low-Latency Lock** (`WIFI_MODE_FULL_LOW_LATENCY`) OFF by default to keep CPU, GPU, and Wi-Fi modem cool.
- **Automatic Daemon Protocol Upgrade (`PONG 270`)**: Automatically replaces older `v2.6.x` daemon instances upon install.

## [v2.6.3] - 2026-12-08
### Fixed
- **Fixed Main-Screen Multitasking / Recents Glitch (ColorOS / RealmeUI / OxygenOS / Android 14–16)**: Isolated virtual displays cleanly from Display #0 by enabling `FLAG_OWN_FOCUS` + `FLAG_OWN_DISPLAY_GROUP` (`T1-Iso14+`) while removing `FLAG_SHOULD_SHOW_SYSTEM_DECORATIONS`, `FLAG_PRESENTATION`, and `FLAG_DEVICE_DISPLAY_GROUP` so landscape games on virtual displays never rotate or break Recents gestures on your main phone screen.
- **Excluded Virtual-Display Games from Main Recents Stack**: Launched apps onto virtual displays with `FLAG_ACTIVITY_EXCLUDE_FROM_RECENTS` (`0x10800000`) so your phone's Recents list stays clean while keeping normal behavior when moving an app back to the main screen (`To My Screen`).
- **Improved Android 14–16 Watchdog Detection & Daemon Refresh (`PONG 263`)**: Improved `dumpsys activity activities` matching (`Hist  #0` / `ActivityRecord`) to prevent unnecessary refocus calls and automatically upgrade older daemon instances.

## [v2.6.2] - 2026-12-08
### Fixed
- **Fixed Fullscreen Viewer Header Jump**: Shortened viewer screen titles to compact **`Screen 1`–`5`** (`Màn 1`–`5`) and locked single-line ellipsizing across the header title, subtitle, and FPS indicator so the top bar never shifts vertically when FPS updates or when switching between screens.

## [v2.6.1] - 2026-12-08
### Security
- Security update.

## [v2.6.0] - 2026-12-08
### Added
- **Exact 1:1 Multi-Screen Gesture Sync (`Đồng bộ cử chỉ`)**: Added a dedicated Gesture Sync panel right below the FPS Limiter allowing you to toggle sync and choose exactly which screens (`#1` – `#5`) mirror touches and swipes (`Select All` / `Clear` included). Unselected screens remain completely independent.
- **Sub-Millisecond In-Daemon Input Fan-Out**: Mirrors every `MotionEvent` (taps, long-presses, swipes, joystick drags, up to 10-finger multi-touch), `KeyEvent` (Back), and text input directly inside the UID-2000 daemon with exact normalized logical coordinates and identical timestamps — plus automatic `ACTION_CANCEL` cleanup if sync is toggled mid-touch.
- **Fullscreen Viewer Quick Sync Toggle (`🔗`)**: Added a live `🔗` indicator and 1-tap toggle pill in `VirtualScreenActivity` plus linked-tab markers (`🔗`) so you can see and toggle sync without leaving your game.
- **Automatic Daemon Protocol Upgrade (`PONG 260`)**: Seamlessly refreshes any running daemon from older versions.

## [v2.5.0] - 2026-12-08
### Added
- **5 Independent Virtual Displays**: Expanded from 3 to **5 simultaneous virtual displays** (`VScreen #1` through `VScreen #5`), complete with a compact 5-tab viewer switcher (`VD #1`–`#5`), per-screen controls, and per-screen notifications.
- **Virtual Display FPS Limiter (Battery Saver)**: Replaced the static virtual display section header with an interactive **FPS Limiter** control (`Normal`, `30`, `20`, `15`, `10`, `5` FPS). Selecting a numeric cap throttles all virtual displays immediately via `VirtualDisplayConfig.setRequestedRefreshRate` (Android 14+), `Surface.setFrameRate` (Android 11+), native `cmd game set --fps` (Android 12+), and paced buffer draining; selecting `Normal` applies zero intervention and restores default FPS automatically.
- **Automatic Daemon Protocol Upgrade (`PONG 250`)**: Automatically refreshes any running `v2.4.0` daemon to the new 5-screen + FPS-limiter engine.

## [v2.4.0] - 2026-12-08
### Added
- **Mandatory In-App GitHub Auto-Updater**: Automatically checks `mahirushinna/TriGuard-VScreen` GitHub Releases (with zero-rate-limit redirect fallback) while remaining offline-safe when there is no internet connection.
- **Forced Update Enforcement**: Displays a non-dismissible update dialog (blocking Back/dismissal across both Dashboard and Virtual Screen Viewer) whenever a newer release is available on GitHub, displaying the version bump and release notes.
- **1-Tap In-App APK Download & Native Android Update**: Tapping **Update Now** downloads the official `.apk` inside the app with a live progress bar, validates APK integrity and package identity, requests `REQUEST_INSTALL_PACKAGES` once if needed (auto-resuming on return), and launches Android's native `PackageInstaller` 1-tap update dialog.

## [v2.3.2] - 2026-12-08
### Changed & Improved
- **Streamlined Dashboard UI**: Removed the ADB one-command setup panel, the Live System Console log box, and the MediaProjection fallback button for a cleaner, faster, Shizuku-focused interface.
- **Lower Runtime Overhead**: Stripped unnecessary in-memory log buffers and status log serialization from both the app and UID-2000 daemon (`STATUS` payloads are smaller and produce less GC pressure), and removed the unused `FOREGROUND_SERVICE_MEDIA_PROJECTION` permission.
- **Automatic Daemon Upgrade**: Bumped daemon protocol ping so upgrading from `v2.3.1` seamlessly refreshes any existing background daemon.

## [v2.3.1] - 2026-12-08
### Fixed
- **Fixed Shizuku Managed Daemon Launch (`LOCAL FALLBACK` bug)**: Fixed POSIX shell syntax (`export CLASSPATH=...; exec app_process ...`) when launching the managed UID-2000 daemon via Shizuku, plus added live stderr diagnostics to the console log.
- **Fixed Android 15/16 Edge-to-Edge Status Bar Overlap**: Added `fitsSystemWindows(true)` to `MainActivity` and `VirtualScreenActivity` so the top header never clips behind the status bar.

## [v2.3.0] - 2026-12-08
### Added
- **Mute Virtual Screens Only (`🔇` / `🔊`)**: Silence all virtual displays at once or toggle audio per screen (#1, #2, #3) directly from the Dashboard or Fullscreen Viewer using per-app `PLAY_AUDIO` + `TAKE_AUDIO_FOCUS` isolation—your main phone apps (TikTok, YouTube, music, calls) remain completely unaffected. Audio automatically restores when unmuted, moved to the main screen, or stopped.
- **One-Time First-Launch Language Setup**: Pick **English** or **Tiếng Việt** once on first launch and keep that selection permanently.

### Fixed
- **Fixed Ghost App Relaunch After Swiping TriGuard from Recents**: Added a 12-second heartbeat dead-man's switch inside `VirtualDisplayDaemon`, clean daemon shutdown in `onTaskRemoved` / `onDestroy`, safer default non-detached daemon lifecycle, and automatic cleanup of any orphaned daemon left over from older versions—swiping TriGuard away now cleanly stops background relaunches so apps never get stuck reopening.

## [v2.2.0] - 2026-12-08
### Performance & Touch Overhaul
- **30–40 FPS Persistent Binary Live Stream**: Replaced slow Base64 polling with a persistent `TCP_NODELAY` binary frame stream + off-main-thread `SurfaceView` rendering and reusable `Bitmap` buffers (eliminates stutter & GC lag).
- **Sub-Millisecond Native Multi-Touch (`InputManager.injectInputEvent`)**: Replaced shell `input` subprocesses with direct in-process `MotionEvent` & `KeyEvent` injection over a persistent binary input socket — real-time dragging, scrolling, long-press, and up to 10-finger multi-touch!
- **Auto-Upright Landscape Games & 1-Tap Rotate**: Automatically corrects sideways landscape games (such as Free Fire MAX) with exact logical display touch mapping, plus a **`⟳ Rotate`** button for fullscreen landscape gameplay.
- **Cold-Start Grace Period**: Added a 10-second cold-start grace period in the watchdog so heavy Unity/3D games finish booting smoothly without premature relaunches.
- **Auto-Upgrade Stale Daemon**: Automatically replaces older background daemon instances when upgrading to v2.2.0.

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
