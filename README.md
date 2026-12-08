# Little Light

Game sinh tồn 2D được xây dựng bằng Unity 6000.4.7f1, hỗ trợ Tiếng Việt và English.

## Bản cập nhật 1.0.4

Đã phát hành ngày 08/12/2026 cho Windows và Android. [Tải bản 1.0.4](https://github.com/Khanhshn/LittleLight/releases/tag/v1.0.4).

- Mobile: máu → vàng → EXP ở góc trái trên; vũ khí xếp dọc giữa mép trái; pause ở góc phải trên.
- Đồng hồ, tên khu vực, chương/màn và thông tin rương được căn giữa theo chiều ngang trên mobile.
- Đồng hồ đếm ngược từ 08:00 về 00:00, sau đó vào đấu trường boss; tạm dừng hoặc chọn nâng cấp sẽ dừng đồng hồ.
- Joystick xám mới có viền, núm và dấu hướng rõ hơn. Có thể chỉnh kích cỡ, vị trí, độ hiển thị trong **Điều khiển & HUD**; lưu riêng dọc/ngang.
- Bỏ các dòng hướng dẫn WASD/tự ngắm/không hao pin và “Sống sót 08:00” khỏi giao diện. Tên khu vực thay cho chữ Little Light trên menu/HUD.
- Ảnh menu mới phủ kín màn hình, có shade đen; nhân vật có biểu cảm lo sợ và cầm đèn pin thẳng.

## Tải game

- **Windows:** [LittleLight-Windows.zip](https://github.com/Khanhshn/LittleLight/releases/download/v1.0.4/LittleLight-Windows.zip) — giải nén toàn bộ rồi chạy `Little Light.exe`. Giữ nguyên các tệp và thư mục đi kèm.
- **Android ARM64:** [LittleLight.apk](https://github.com/Khanhshn/LittleLight/releases/download/v1.0.4/LittleLight.apk) — Android 8.0/API 26 trở lên; phiên bản ứng dụng 1.0.4, mã phiên bản 5.
- **Kiểm tra tải xuống:** [SHA256SUMS.txt](https://github.com/Khanhshn/LittleLight/releases/download/v1.0.4/SHA256SUMS.txt) — checksum của hai bản cài đặt 1.0.4.

Xem tất cả phiên bản tại [GitHub Releases](https://github.com/Khanhshn/LittleLight/releases).

## Điều khiển

- PC: WASD hoặc phím mũi tên để di chuyển; Escape hoặc nút pause để tạm dừng.
- Android: dùng joystick trên màn hình; mở **Điều khiển & HUD** từ menu chính hoặc menu tạm dừng để căn chỉnh.
- Đèn pin tự nhắm kẻ địch gần nhất. Chọn nâng cấp khi lên cấp và xác nhận để tiếp tục.

## Kiểm tra bản build 1.0.4

Bản build ngày 07/12/2026: Windows và Android đều thành công với 0 lỗi. 452 kiểm tra trong Unity đã đạt; bố cục mobile đã được xem ở cả màn hình dọc và ngang. APK ARM64 đã được xác minh chữ ký v2. SHA-256 của hai bản cài đặt trên GitHub khớp tệp build cục bộ. Android chưa được kiểm thử trên thiết bị thật.

Xem [ghi chú phiên bản 1.0.4](releases/v1.0.4.md) và [checksum](releases/v1.0.4.sha256).

Kho này phân phối các bản build qua **GitHub Releases**. `.gitignore` bỏ qua thư mục build, Library, Temp, Logs và tệp IDE.
