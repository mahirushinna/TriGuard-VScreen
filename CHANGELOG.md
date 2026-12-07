# Changelog

## [v2.0.0] - 2026-12-08
### Added
- **Trình xem Màn hình ảo toàn màn hình (`VirtualScreenActivity`)**: hỗ trợ chuyển nhanh 3 màn hình ảo (`Màn #1 / #2 / #3`), chạm (tap), vuốt/cuộn (swipe), nhập văn bản + `Enter`, phím `Quay lại`, `Ứng dụng`, `Sang màn hình của tôi (Display #0)`, và `Dừng` riêng từng màn.
- **Hệ thống thông báo theo từng màn ảo + Wake Lock**: 1 thông báo tổng Wake Lock kèm nút bật/tắt nhanh và N thông báo riêng tương ứng số màn ảo đang chạy (1–3).
- **Khóa Wake Lock bất tử**: giữ toàn bộ màn hình ảo và game sống liên tục cho đến khi người dùng chủ động bấm Dừng.
- **Bảo vệ bản phát hành cấp cao**: R8 Full-Mode Aggressive Obfuscation, Compile-Time 256-bit String Encryption, Runtime APK Signature Integrity Check.

### Fixed
- Sửa triệt để lỗi không nhận diện / không gọi được hộp thoại cấp quyền Shizuku bằng cách bổ sung quyền chuẩn `moe.shizuku.manager.permission.API_V23` và `moe.shizuku.client.V3_SUPPORT`, kèm cơ chế tự kích hoạt hộp thoại cấp quyền khi quay lại app.
- Nâng độ phân giải mặc định lên `540×960@240dpi` sắc nét hơn và tối ưu phân tích `dumpsys` không phụ thuộc `grep` (tương thích tốt hơn với Xiaomi HyperOS / MIUI / Android 14–16).

## [v1.0.0] - 2026-12-08
- Bản phát hành đầu tiên với 3x VirtualDisplay Daemon, Watchdog tự phục hồi, Foreground Service + WakeLock + WifiLock, Local Presentation fallback và MediaProjection dự phòng.
