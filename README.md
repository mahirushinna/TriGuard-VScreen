<div align="center">

<img src="assets/banner.svg" alt="TriGuard VScreen Banner" width="100%" />

<br/>

# 🛡️ TriGuard VScreen
### Run & Keep **5 Android Apps / Games Alive Simultaneously** on **5 Independent Virtual Displays** — Zero Root Required

<p>
  <a href="https://triguard-stats.triguard-09d29c.workers.dev/dl/latest">
    <img src="https://img.shields.io/github/v/release/mahirushinna/TriGuard-VScreen?style=for-the-badge&color=10B981&label=Download%20APK" alt="Latest Release"/>
  </a>
  <img src="https://img.shields.io/badge/Android-8.0%20%E2%80%93%2017-38BDF8?style=for-the-badge&logo=android&logoColor=white" alt="Android 8-17"/>
  <img src="https://img.shields.io/badge/Root-Not%20Required-0EA5E9?style=for-the-badge" alt="No Root"/>
  <img src="https://img.shields.io/badge/Shizuku-UID%202000-F59E0B?style=for-the-badge" alt="Shizuku UID 2000"/>
  <img src="https://img.shields.io/badge/Languages-English%20%7C%20Ti%E1%BA%BFng%20Vi%E1%BB%87t-8B5CF6?style=for-the-badge" alt="Bilingual"/>
  <img src="https://img.shields.io/badge/Build-R8%20%2B%20Encrypted-DC2626?style=for-the-badge" alt="Hardened Build"/>
</p>

<h3>
  👉 <a href="https://triguard-stats.triguard-09d29c.workers.dev/dl/latest">Download TriGuard VScreen v2.8.5 (.APK)</a> 👈
</h3>

</div>

---

## ✨ Why TriGuard VScreen?

On modern Android (OriginOS, ColorOS, HyperOS, MIUI, OneUI, Stock Android 12–17), switching away from a game or locking your phone immediately demotes the app to background (`BG` / `CACHED`) where Android's Low Memory Killer (LMK), Doze mode, and OEM battery managers aggressively **kill it**.

**TriGuard VScreen** solves this **without Root** by spinning up **5 independent system-level Virtual Displays (UID 2000)** via **Shizuku**, keeping **all 5 selected apps/games in active `TOP / RESUMED` multi-resume state simultaneously**, reinforced by a **Battery-Saving Virtual Display FPS Limiter**, an **Immortal WakeLock**, and an automatic **PID/OOM Watchdog**.

| Feature | Standard Background | Single Virtual Display | 🛡️ **TriGuard VScreen (5x VScreen)** |
| :--- | :---: | :---: | :---: |
| No Root Required | ✅ | ✅ | ✅ |
| Apps kept in active `TOP` state simultaneously | 1 (physical screen) | 1 | **5 independent apps at once** |
| Keeps running after leaving viewer or locking screen | ❌ | ✅ | ✅ |
| Live interactive viewer (Tap, Swipe, Text, Switch) | ❌ | ✅ | ✅ (**Instant switch #1 – #5**) |
| Exact 1:1 Multi-Screen Gesture Sync | ❌ | ❌ | ✅ (**Pick which screens #1–#5 sync**) |
| Virtual Display FPS Limiter (Battery Saver) | ❌ | ❌ | ✅ (**Normal / 30 / 20 / 15 / 10 / 5 FPS**) |
| Notification bar WakeLock + per-screen notifications | ❌ | 1 notification | **1 WakeLock + N per active screen** |
| Automatic recovery if an app crashes or gets killed | ❌ | Limited | ✅ (**Continuous PID & OOM Watchdog**) |
| Doze / AppOps / Standby Bucket / Phantom Process fix | ❌ | ❌ | ✅ (**All applied automatically**) |
| Built-in Language Support | — | Single | **Full English & Tiếng Việt** |

---

## 🚀 Key Features (v2.8.5)

### 1. 🔗 Exact 1:1 Multi-Screen Gesture Sync
- **Pixel-Accurate Mirroring (< 1ms Latency)**: Mirrors taps, holds, swipes, joystick drags, multi-touch (up to 10 fingers), Back key, and text input identically across synced virtual displays inside the UID-2000 daemon using exact logical coordinates and shared timestamps.
- **Selective Screen Grouping (`#1` – `#5`)**: Pick exactly which virtual screens participate in sync (e.g., sync `#1, #2, #3` while `#4, #5` stay completely independent) directly from the dashboard card right below the FPS limiter, with quick **Select All / Clear** actions and a 1-tap **`🔗`** live toggle inside the fullscreen viewer.

### 2. ❄️ Deep Thermal & Battery Engine + 5 Independent Virtual Displays
- **5 Independent Virtual Displays**: Run and keep up to **5 apps/games simultaneously** in active `TOP` state (`VScreen #1` through `VScreen #5`), each with its own `Display #ID`, independent controls, and dedicated notification.
- **Zero-Readback Idle Surface Swapping**: When you close the viewer or lock your phone, each virtual display hot-swaps its output surface to a GPU-only opaque sink (`ImageFormat.PRIVATE` + `USAGE_GPU_SAMPLED_IMAGE`) — keeping every game active in `STATE_ON / TOP` with **zero GPU→CPU readback, zero Bitmap allocation, and zero background JPEG encoding**.
- **Safe Multi-Layer FPS Limiter (`Normal` / `30` / `20` / `15` / `10` / `5` FPS)**:
  - Choose **`Normal`** for zero intervention (full default FPS).
  - Select **`30` / `20` / `15` / `10` / `5` FPS** to throttle **all virtual displays** immediately via `VirtualDisplayConfig.setRequestedRefreshRate`, `Surface.setFrameRate(..., CHANGE_FRAME_RATE_ALWAYS)`, and Android 12+ `cmd game set --fps` — keeping Game Mode in `standard` without viewport downscaling so games stay sharp and never trigger OEM aggressive background-freeze modes. Restores normal FPS automatically when reset, moved to the main screen, or stopped.
- **Ultra-Cool 16px-Aligned Resolution Presets**: Ships with balanced **`368×640`** default plus an **`272×480 (Cool)`** ultra-light preset (4× fewer pixels than `544×960`), alongside `544×960` and `720×1280` HD — all 16px-aligned for zero-copy hardware video encoding.

### 3. ⚡ Zero-Copy Hardware HEVC / H.264 60 FPS Live Stream (Snapdragon & MediaTek Dimensity Engine)
- **Scrcpy-Style Hardware MediaCodec Pipeline (Up to 60 FPS)**: Directly connects the active Virtual Display to your device's hardware video encoder (`COLOR_FormatSurface`) and decodes straight onto a hardware-accelerated `TextureView` GPU surface — eliminating CPU Bitmap copying and JPEG compression during live viewing, with automatic 3-tier fallback (**HEVC HW → H.264 HW → Binary JPEG**).
- **Qualcomm Snapdragon 8-Series VPU & Scheduler Tuning (`8 Gen 2`, `8 Gen 3`, `8s Gen 4`, `8 Elite`, `8 Gen 5`, `8 Elite Gen 5`)**: Prioritizes Qualcomm's dedicated Codec2 Venus VPU (`c2.qti.hevc.*` / `c2.qti.avc.*`), Hardware **HEVC (H.265)** (~35% lower bandwidth & cooler VPU thermals), exact `KEY_OPERATING_RATE` + `VBR` + `0 B-frames` + QTI low-latency decoding, efficiency-core thread pinning (`THREAD_PRIORITY_BACKGROUND`), and flagship **LTPO 120Hz/144Hz** refresh-rate matching.
- **MediaTek Dimensity VPU & Mali/Immortalis GPU Engine (`Dimensity 7360`, `9200 / 9200+`, `9300 / 9300+`, `9400 / 9400+ / 9400e`, `9500 / 9500s`)**: Prioritizes MediaTek's dedicated Codec2 VPU (`c2.mtk.hevc.*` on `9200–9500` flagships; low-latency `c2.mtk.avc.*` at up to 45 FPS on `Dimensity 7360`), uses `CBR` + `1s I-frame` + `KEY_LATENCY=0` to prevent `c2.mtk` encoder queue congestion, and uses safe `HardwareBuffer.isSupported()` Mali/Immortalis zero-readback `RGBA_8888` idle surfaces to avoid MediaTek AFBC/gralloc stalls.
- **Android 16 & Android 17 (API 36–37) Ready + Live Thermal HAL Guard**: Uses `VirtualDisplayConfig.setHomeSupported(false)` and `--windowingMode 1` fullscreen enforcement so Android 16/17 Desktop Windowing never shrinks games into floating windows, plus live Thermal HAL monitoring (`❄️ Cool` / `🌡️ Warm` / `🔥 Hot`) that gracefully reduces live stream load under elevated heat.
- **Native Multi-Touch (< 1ms Latency)**: Injects real Android `MotionEvent` & `KeyEvent` streams directly via in-process `InputManager.injectInputEvent` (up to 10 simultaneous fingers — real-time drag, hold, joystick, and rapid taps).
- **Auto-Upright Landscape Games + 1-Tap Rotate**: Automatically detects landscape game rotation (e.g., Free Fire MAX), rotates the display upright via hardware GPU `TextureView` matrix transform with pixel-accurate touch mapping, and provides a 1-tap **`⟳ Rotate`** fullscreen landscape mode.
- **Mute Virtual Screens Only (`🔇` / `🔊`)**: Silence all virtual displays—or mute individual Screens #1–#5—using per-app `PLAY_AUDIO` + `TAKE_AUDIO_FOCUS` isolation without affecting TikTok, YouTube, Spotify, or calls on your main screen. Audio is automatically restored when unmuted, moved to the main display, or stopped.

### 4. 🔄 Forced In-App Auto-Updater (GitHub Releases)
- **Automatic Update Check**: Detects new official releases on GitHub automatically (with redirect fallback for zero API rate-limit issues) while remaining completely offline-safe when no internet is available.
- **Mandatory Update Enforcement**: When a newer release is published, users are prompted with a non-dismissible update dialog showing the new version and changelog.
- **1-Tap In-App Download & Update**: Downloads the verified `.apk` directly inside the app with live progress and launches Android's native `PackageInstaller` update prompt (automatically resumes installation as soon as *Install unknown apps* permission is granted).

### 5. 🌐 Full Bilingual UI (English & Tiếng Việt)
- Clean one-time first-launch setup lets you choose **English** or **Tiếng Việt** permanently across all screens, controls, and notifications.

### 6. 🖥️ Fullscreen Interactive Viewer & Per-Screen Notifications
- Creates up to **5 separate Virtual Displays** (`Display #ID` per slot) with a 5-tier adaptive flag engine (`T1-Full14+` → `T5-Minimal`) for broad compatibility across **Android 8 through Android 16** (including strict Android 15/16 `ADD_TRUSTED_DISPLAY` handling).
- **Fullscreen Interactive Viewer**:
  - Instant top tab switcher for **VD #1 / #2 / #3 / #4 / #5**.
  - Aspect-accurate **Tap** and **Swipe/Scroll** gesture injection.
  - Direct **Text Input + Enter** bar for typing into focused fields inside games/apps.
  - Quick navigation controls: **Back** · **Apps (launch/switch app directly on that virtual screen)** · **To My Screen (move app to Display #0)** · **Stop (per-screen stop)**.
  - **Smart Battery Saver**: streams live frames only while you are viewing; pressing Back or Home stops frame encoding completely while **all 5 virtual displays and games stay running in the background**.
- **Master WakeLock Notification & 1 Notification Per Active Screen (`#1`–`#5`)**: toggle Wake Lock or Stop All directly from the notification shade, or tap any screen's notification to jump straight into it.

### 7. 🛡️ Complete No-Root Anti-Kill Stack
- **One-Tap Shizuku Integration** (full `API_V23` + `V3_SUPPORT` compliance with automatic permission prompt).
- **OriginOS (vivo / iQOO) Anti-Kill & Detached Survival**: Runs the UID-2000 daemon in a detached `setsid` session on OriginOS so `com.vivo.pem` / `com.vivo.rms` / `com.vivo.sps` background kills never tear down active virtual displays or crash running games, automatically unfreezes/revives `GuardForegroundService` (`ACTION_REATTACH`), includes a 1-tap **`OriginOS BG ⚙`** Autostart/High-Background-Power shortcut, and strictly respects explicit user Force Stop (`ApplicationExitInfo` + `stopped=true`).
- **Async Startup & Anti-Freeze Watchdog**: Offloads all per-app `deviceidle` / `appops` / Shizuku whitelisting onto a dedicated background worker so virtual displays launch in under a second, while pure-Java `/proc` liveness, freezer, and render-stall checks keep every game running smoothly.
- **Adaptive Background Service**: Scales polling down to `8s` (screen on) / `12s` (screen off), suppresses redundant notification updates, and keeps the Wi-Fi low-latency lock and dashboard mini-previews OFF by default for cooler thermals and longer battery life.
- **Automatic System Exemptions**: `cmd deviceidle whitelist`, `tempwhitelist`, `appops RUN_IN_BACKGROUND / RUN_ANY_IN_BACKGROUND / WAKE_LOCK / START_FOREGROUND / SYSTEM_EXEMPT_* allow`, `am set-standby-bucket active`, and **Android 12+ Phantom Process Killer + Cached App Freezer** mitigation.
- **Clean Lifecycle & 60s WakeLock Heartbeat Guard**: automatically stops background relaunches when TriGuard is swiped from Recents (35s guard when WakeLock is off; generous 60s tolerance under WakeLock against OEM Doze jitter), with an optional **Detached Daemon** toggle if you want background persistence without the app process.
- **Local Fallback Layers**: `ForegroundService (specialUse)`, Local 5x Presentation VirtualDisplays, draggable Floating Status Pill overlay, optional Accessibility Watchdog, and `BOOT_COMPLETED` auto-restore.

---

## 🧠 Architecture

```mermaid
flowchart LR
    UI["TriGuard Dashboard & Fullscreen VirtualScreen Viewer"] -->|"Loopback TCP 127.0.0.1:47291"| D["VirtualDisplay Daemon (UID 2000 · Shizuku)"]
    FGS["GuardForegroundService (WakeLock + WifiLock + Per-Screen Notifications)"] --> D
    D --> VD1["VirtualDisplay #1 → App / Game 1 (TOP)"]
    D --> VD2["VirtualDisplay #2 → App / Game 2 (TOP)"]
    D --> VD3["VirtualDisplay #3 – #5 → Apps / Games 3–5 (TOP)"]
    D -->|"Watchdog PID/OOM + Whitelist"| W["Auto-Recover & Anti-Kill"]
```

---

## 📲 Quick Start Guide

### Step 1: Install the APK
1. Download **`TriGuard-VScreen-v2.8.5.apk`** via [**Direct APK Download**](https://triguard-stats.triguard-09d29c.workers.dev/dl/latest) (or from [**GitHub Releases**](https://github.com/mahirushinna/TriGuard-VScreen/releases/latest)).
2. Install on your Android device (Android 8.0 – 17) and select **English** or **Tiếng Việt** on launch.

### Step 2: Grant Core Permissions (1-Tap Top Chips)
1. **Grant Shizuku**:
   - Start **Shizuku** via *Wireless Debugging*.
   - Return to **TriGuard VScreen** → tap **GRANT SHIZUKU PERMISSION NOW** → select **Allow**.
2. Tap **Ignore Battery** and **Allow Notif** on the top status chip bar.

### Step 3: Pick Up to 5 Apps, Choose FPS & Launch
1. Select your desired **Virtual Display FPS** (`Normal`, `30`, `20`, `15`, `10`, or `5` FPS) for battery savings.
2. Assign up to **5 apps/games** to **VScreen #1** through **VScreen #5**.
3. Tap **START 5 VIRTUAL DISPLAYS** (or launch any screen individually with **Open Screen #1–#5**).
4. Keep **Wake Lock** enabled — you can freely leave the viewer or turn off your physical screen while all 5 apps stay alive with individual notifications.

---

## 🔒 Release Security & Integrity

Official release binaries are hardened against tampering and unauthorized repackaging:
- **R8 Full-Mode Aggressive Obfuscation & Shrinking** (class repackaging, aggressive overloading, complete debug metadata stripping).
- **Compile-Time 256-Bit String Encryption** (unique random key generated per release build).
- **Runtime APK Signature Integrity Guard** (refuses to run if modified and re-signed with an unauthorized key).
- Signed with **APK Signature Scheme v2 + v3** and 4-byte aligned uncompressed `resources.arsc` for Android 11–16 compatibility.

### Official Verification (`v2.8.5`)
- **Package Name:** `com.triguard.vscreen`
- **APK SHA-256:** `5533a41f40e59c51e5d21597e4787c610927d9de164f2d4687cffd942725f9cf`
- **Signing Cert SHA-256:** `6c9fb12af6e90a677459645fb533ec3e7156e7177c550bd2c9e252bce33364ff`

---

## ❓ Frequently Asked Questions (FAQ)

<details>
<summary><b>1. Do my 5 games stay alive if I leave the Virtual Screen viewer or lock my phone?</b></summary>
<br/>
<b>Yes.</b> With <b>Wake Lock</b> enabled, all 5 virtual displays run independently at UID 2000 alongside <code>PARTIAL_WAKE_LOCK</code> + <code>WifiLock</code>. You can switch to any other app or turn off your physical screen—your virtual screens remain active until you explicitly tap <b>Stop</b>.
</details>

<details>
<summary><b>2. Any extra tips for Xiaomi (HyperOS / MIUI) devices?</b></summary>
<br/>
Set TriGuard's battery saver mode to <b>No restrictions</b> and enable <b>Autostart</b> in MIUI/HyperOS App Info so the system never dismisses the Wake Lock service or per-screen notifications.
</details>

---

<div align="center">
  <sub>If TriGuard VScreen helps you, please drop a ⭐ <b>Star</b> on this repository!</sub>
</div>
