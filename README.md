<div align="center">

<img src="assets/banner.svg" alt="TriGuard VScreen Banner" width="100%" />

<br/>

# 🛡️ TriGuard VScreen
### Chạy & Giữ Đồng Thời **3 Ứng Dụng / Game** Trên **3 Màn Hình Ảo Độc Lập** — Không Cần Root!

*Run and keep **3 Android apps/games simultaneously in active TOP state** on **3 independent Virtual Displays** — 100% No-Root.*

<p>
  <a href="https://github.com/mahirushinna/TriGuard-VScreen/releases/latest">
    <img src="https://img.shields.io/github/v/release/mahirushinna/TriGuard-VScreen?style=for-the-badge&color=10B981&label=T%E1%BA%A3i%20APK" alt="Latest Release"/>
  </a>
  <img src="https://img.shields.io/badge/Android-8.0%20%E2%80%93%2016-38BDF8?style=for-the-badge&logo=android&logoColor=white" alt="Android 8-16"/>
  <img src="https://img.shields.io/badge/Root-Kh%C3%B4ng%20C%E1%BA%A7n-0EA5E9?style=for-the-badge" alt="No Root"/>
  <img src="https://img.shields.io/badge/Shizuku%20%2F%20ADB-UID%202000-F59E0B?style=for-the-badge" alt="Shizuku ADB"/>
  <img src="https://img.shields.io/badge/APK%20Size-~90%20KB-6366F1?style=for-the-badge" alt="90 KB"/>
  <img src="https://img.shields.io/badge/Build-R8%20%2B%20Encrypted-DC2626?style=for-the-badge" alt="Hardened Build"/>
</p>

<h3>
  👉 <a href="https://github.com/mahirushinna/TriGuard-VScreen/releases/latest">Tải Xuống TriGuard VScreen v2.0.0 (.APK)</a> 👈
</h3>

</div>

---

## ✨ Tại sao nên dùng TriGuard VScreen?

Trên Android, khi bạn chuyển sang app khác hoặc tắt màn hình, hệ thống (LMK / Doze / Battery Killer / HyperOS / MIUI / OneUI) sẽ nhanh chóng đưa game/app xuống nền (`BG` / `CACHED`) rồi **tự động tắt (kill)** để giải phóng RAM.

**TriGuard VScreen** giải quyết triệt để vấn đề này mà **KHÔNG CẦN ROOT** bằng cách tạo **3 Virtual Display (màn hình ảo) độc lập ở mức hệ thống (UID 2000)** thông qua **Shizuku** hoặc **ADB**, giúp **cả 3 ứng dụng cùng ở trạng thái `TOP / RESUMED` song song**, kết hợp **Wake Lock bất tử** và **Watchdog tự hồi sinh**.

| Tiêu chí | Chạy nền thường | Màn hình ảo đơn (1 app) | 🛡️ **TriGuard VScreen (3x VScreen)** |
| :--- | :---: | :---: | :---: |
| Không cần Root máy | ✅ | ✅ | ✅ |
| Số app giữ `TOP` đồng thời | 1 (màn chính) | 1 | **3 ứng dụng độc lập cùng lúc** |
| Thoát ra màn chính vẫn giữ game chạy | ❌ | ✅ | ✅ |
| Xem trực tiếp & chạm/vuốt/gõ chữ trong màn ảo | ❌ | ✅ | ✅ (**Chuyển nhanh Màn #1 / #2 / #3**) |
| Thanh thông báo Wake Lock + thông báo riêng từng màn | ❌ | 1 thông báo | **1 Wake Lock + N thông báo theo số màn bật** |
| Tự phục hồi nếu game bị văng/kill | ❌ | Hạn chế | ✅ (**Watchdog theo dõi PID & OOM liên tục**) |
| Chống Doze / App Standby / Phantom Process Killer | ❌ | ❌ | ✅ (**Tự áp dụng toàn bộ**) |
| Dung lượng APK | — | 5–30 MB | **Siêu nhẹ ~90 KB** |

---

## 🚀 Tính năng nổi bật (v2.0.0)

### 1. 🖥️ 3 Màn Hình Ảo Độc Lập & Tương Tác Trực Tiếp
- Tạo tối đa **3 màn hình ảo riêng biệt** (`Display #ID` tách rời cho Slot 1, Slot 2, Slot 3) tương thích **Android 8 đến Android 16** (tự hạ tầng cờ thông minh 5 cấp từ `T1-Full14+` → `T5-Minimal`, vượt lỗi `ADD_TRUSTED_DISPLAY` trên Android 15/16).
- **Trình xem toàn màn hình trực quan**:
  - Thanh chuyển nhanh **Màn #1 / Màn #2 / Màn #3** ngay trên đầu.
  - Hỗ trợ **Chạm (Tap)**, **Vuốt/Cuộn (Swipe)** chuẩn tỷ lệ khung hình, **Nhập văn bản + Enter** trực tiếp vào ô đang chọn.
  - 4 phím điều khiển nhanh: **Quay lại (`Back`)** · **Ứng dụng (mở/đổi app ngay trên màn ảo)** · **Sang màn hình của tôi (`Display #0`)** · **Dừng riêng màn đó**.
  - **Tiết kiệm pin thông minh**: chỉ stream ảnh trực tiếp (~4.5 FPS) khi bạn đang mở xem; khi bấm `←` hoặc Home thoát ra ngoài, luồng ảnh tự dừng hoàn toàn trong khi **cả 3 màn ảo và game vẫn chạy nền bình thường**.

### 2. 🔔 Hệ Thống Thông Báo & Wake Lock Bất Tử
- **Thông báo tổng Wake Lock**: hiển thị số màn ảo đang hoạt động + trạng thái `(đang giữ wake lock)`, có sẵn nút **Bật/Tắt Wake Lock** và **Dừng tất cả** ngay trên thanh thông báo.
- **Thông báo riêng cho từng màn ảo**: bật bao nhiêu màn ảo thì có đúng bấy nhiêu thông báo riêng (`Màn hình ảo #1`, `#2`, `#3`). Chạm vào thông báo nào sẽ mở thẳng màn ảo đó, hoặc bấm **Dừng màn #N** độc lập.
- **Khóa Wake Lock (`PARTIAL_WAKE_LOCK` + `WifiLock` + Daemon Lock-In)**: khi bật Wake Lock, mọi màn hình ảo đang chạy **sẽ không tự tắt** và chạy liên tục kể cả khi tắt màn hình chính, cho tới khi chính bạn bấm **Dừng**.

### 3. 🛡️ Đa Tầng Giữ Nền Toàn Diện (All-in-One No-Root)
- **Shizuku 1 chạm** (tích hợp chuẩn `API_V23` / `V3_SUPPORT`, bấm là gọi thẳng hộp thoại cấp quyền Shizuku).
- **ADB 1 dòng lệnh** (dùng được ngay cả khi máy không cài Shizuku, hỗ trợ cả Wireless ADB).
- **Watchdog tự phục hồi**: kiểm tra `PID`, `oom_score_adj` và `ResumedActivity` mỗi 3–15s; tự khởi chạy lại game lên đúng `Display #ID` nếu bị hệ thống kill.
- **Whitelist hệ thống tự động**: `cmd deviceidle whitelist`, `appops RUN_IN_BACKGROUND / RUN_ANY_IN_BACKGROUND / WAKE_LOCK allow`, `am set-standby-bucket active`, và chống **Phantom Process Killer** (Android 12+).
- **Daemon độc lập (`nohup`)**: 3 màn hình ảo tiếp tục sống ngay cả khi bạn vuốt đóng ứng dụng TriGuard.
- **Tầng dự phòng cục bộ**: `ForegroundService (specialUse)` + `Local 3x Presentation VD` + `MediaProjection VScreen` + `Mini Overlay nổi` + `Accessibility Watchdog` + tự khởi chạy lại sau Reboot (`BOOT_COMPLETED`).

---

## 🧠 Kiến Trúc Hoạt Động

```mermaid
flowchart LR
    UI["TriGuard UI & VirtualScreen Viewer"] -->|"Loopback TCP 127.0.0.1:47291"| D["VirtualDisplay Daemon (UID 2000 · Shizuku / ADB)"]
    FGS["GuardForegroundService (WakeLock + WifiLock + Per-Slot Notifications)"] --> D
    D --> VD1["VirtualDisplay #1 → App/Game 1 (TOP)"]
    D --> VD2["VirtualDisplay #2 → App/Game 2 (TOP)"]
    D --> VD3["VirtualDisplay #3 → App/Game 3 (TOP)"]
    D -->|"Watchdog PID/OOM + Whitelist"| W["Auto-Recover & Anti-Kill"]
```

---

## 📲 Hướng Dẫn Cài Đặt & Sử Dụng Nhanh

### Bước 1: Tải & cài đặt APK
1. Tải file **`TriGuard-VScreen-v2.0.0.apk`** tại mục [**Releases**](https://github.com/mahirushinna/TriGuard-VScreen/releases/latest).
2. Cài đặt file APK trên điện thoại Android (8.0 trở lên).

### Bước 2: Cấp quyền cơ bản (1 chạm trên thanh chip đầu ứng dụng)
1. **Cấp quyền Shizuku** *(khuyên dùng)*:
   - Mở app **Shizuku** → khởi động dịch vụ bằng *Gỡ lỗi không dây (Wireless Debugging)*.
   - Quay lại **TriGuard VScreen** → bấm **CẤP QUYỀN SHIZUKU NGAY** → chọn **Cho phép**.
2. Bấm **Tắt tối ưu pin (Pin/Doze)** và **Cấp thông báo**.

> **Không dùng Shizuku?** Kéo xuống thẻ **Kích hoạt bằng ADB** ngay trong app, bấm **Copy lệnh ADB** và chạy 1 lần qua PC hoặc Wireless ADB rồi bấm **Kiểm tra Daemon** — tính năng 3 màn hình ảo hoạt động giống hệt 100%!

### Bước 3: Chọn 3 ứng dụng & Bật màn hình ảo
1. Chọn tối đa **3 ứng dụng/game** vào **Màn ảo #1**, **Màn ảo #2**, **Màn ảo #3**.
2. Bấm **BẬT 3 MÀN HÌNH ẢO** (hoặc bật lẻ từng màn bằng nút **Mở màn hình ảo #1/#2/#3**).
3. Đảm bảo **Wake Lock** đang bật → bạn có thể bấm `←` hoặc về màn hình chính dùng việc khác, cả 3 game vẫn chạy ngầm bền bỉ và hiển thị thông báo riêng trên thanh trạng thái!

---

## 🔒 Bảo Mật & Toàn Vẹn Bản Phát Hành

Bản phát hành APK chính thức được bảo vệ đa lớp nhằm chống chỉnh sửa / đóng gói lại trái phép:
- **R8 Full-Mode Aggressive Obfuscation & Shrinking** (repackage + overload + stripping toàn bộ debug metadata).
- **Compile-Time 256-bit String Encryption** (mã hóa chuỗi nội bộ bằng khóa sinh ngẫu nhiên riêng cho từng bản build).
- **Runtime Certificate Integrity Guard** (từ chối chạy nếu APK bị giải nén và ký lại bằng chữ ký giả mạo).
- Ký chuẩn **APK Signature Scheme v2 + v3** với `resources.arsc` không nén & căn lề 4-byte chuẩn Android 11–16.

### Xác minh chữ ký chính thức (`v2.0.0`)
- **Package Name:** `com.triguard.vscreen`
- **APK SHA-256:** `324641a804f5b28e4b59a49f60544f380c6be29d90da9217b9097056e91d72a0`
- **Signing Cert SHA-256:** `6c9fb12af6e90a677459645fb533ec3e7156e7177c550bd2c9e252bce33364ff`

---

## ❓ Câu Hỏi Thường Gặp (FAQ)

<details>
<summary><b>1. Thoát khỏi màn hình ảo hoặc khóa màn hình điện thoại thì 3 game có bị tắt không?</b></summary>
<br/>
<b>Không.</b> Khi bật <b>Wake Lock</b> và <b>Daemon độc lập</b>, cả 3 màn hình ảo chạy ở mức hệ thống (UID 2000) cùng <code>PARTIAL_WAKE_LOCK</code> + <code>WifiLock</code>. Bạn có thể tắt màn hình chính hoặc dùng app khác thoải mái, game chỉ dừng khi bạn tự bấm nút <b>Dừng</b>.
</details>

<details>
<summary><b>2. Máy Xiaomi (HyperOS / MIUI) cần lưu ý gì thêm?</b></summary>
<br/>
Hãy bật <b>Không hạn chế (No restrictions)</b> trong phần <i>Tiết kiệm pin</i> của TriGuard và bật <b>Tự khởi chạy (Autostart)</b> để thanh thông báo Wake Lock không bao giờ bị hệ thống đóng ngầm.
</details>

<details>
<summary><b>3. Tại sao không có trên Google Play?</b></summary>
<br/>
Google Play cấm các ứng dụng sử dụng Shizuku / <code>app_process</code> và quyền tạo màn hình ảo hệ thống cho app khác. Vì vậy TriGuard VScreen được phát hành chính thức miễn phí qua <b>GitHub Releases</b>.
</details>

---

<div align="center">
  <sub>Nếu thấy hữu ích, hãy tặng repo 1 ⭐ <b>Star</b> để ủng hộ phát triển thêm tính năng mới!</sub>
</div>
