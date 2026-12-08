# Little Light

Game sinh tồn 2D được xây dựng bằng Unity 6000.4.7f1, hỗ trợ Tiếng Việt và English.

## Bản cập nhật 1.0.4

Trạng thái cập nhật ngày 08/12/2026:

- **Đã merge:** [PR #1](https://github.com/Khanhshn/LittleLight/pull/1) đã đưa README, ghi chú phiên bản và checksum 1.0.4 vào nhánh `main`.
- **Bản cài đặt:** Windows ZIP và Android APK 1.0.4 đã build và kiểm tra cục bộ, chưa có trên GitHub Releases.
- **Bản tải được:** [1.0.0](https://github.com/Khanhshn/LittleLight/releases/tag/v1.0.0). Việc merge tài liệu không thay thế các tệp cài đặt trong Releases.

Các thay đổi của bản build 1.0.4:

- Mobile: máu → vàng → EXP ở góc trái trên; vũ khí xếp dọc giữa mép trái; pause ở góc phải trên.
- Đồng hồ, tên khu vực, chương/màn và thông tin rương được căn giữa theo chiều ngang trên mobile.
- Đồng hồ đếm ngược từ 08:00 về 00:00, sau đó vào đấu trường boss; tạm dừng sẽ dừng đồng hồ.
- Joystick xám mới có viền, núm và dấu hướng rõ hơn. Có thể chỉnh kích cỡ, vị trí, độ hiển thị trong **Điều khiển & HUD**; lưu riêng dọc/ngang.
- Bỏ các dòng hướng dẫn WASD/tự ngắm/không hao pin và “Sống sót 08:00” khỏi giao diện. Tên khu vực thay cho chữ Little Light trên menu/HUD.
- Ảnh menu mới phủ kín màn hình, có shade đen; nhân vật có biểu cảm lo sợ và cầm đèn pin thẳng.

## Tải game

Bản đang được phân phối là [1.0.0](https://github.com/Khanhshn/LittleLight/releases/tag/v1.0.0). Bản này chưa có các thay đổi 1.0.4 nêu trên. Chọn tệp trong bản phát hành tương ứng:

- **Windows:** `LittleLight-Windows.zip` — giải nén toàn bộ rồi chạy `Little Light.exe`. Giữ nguyên các tệp và thư mục đi kèm.
- **Android ARM64:** `LittleLight.apk`. Bản 1.0.4 sắp phát hành yêu cầu Android 8.0/API 26 trở lên, phiên bản ứng dụng 1.0.4, mã phiên bản 5.
- **Kiểm tra tải xuống:** dùng checksum ghi trong đúng bản phát hành đã tải. [Checksum 1.0.4](releases/v1.0.4.sha256) chỉ áp dụng cho các tệp 1.0.4.

## Điều khiển bản 1.0.4

- PC: WASD hoặc phím mũi tên để di chuyển; Escape hoặc nút pause để tạm dừng.
- Android: dùng joystick trên màn hình; mở **Điều khiển & HUD** từ menu chính hoặc menu tạm dừng để căn chỉnh.
- Đèn pin tự nhắm kẻ địch gần nhất. Chọn nâng cấp khi lên cấp và xác nhận để tiếp tục.

## Kiểm tra bản build 1.0.4

Bản build ngày 07/12/2026: Windows và Android đều thành công với 0 lỗi. 452 kiểm tra trong Unity đã đạt; bố cục mobile đã được xem ở cả màn hình dọc và ngang. APK ARM64 đã được xác minh chữ ký v2. Android chưa được kiểm thử trên thiết bị thật.

Xem [ghi chú phiên bản 1.0.4](releases/v1.0.4.md) và [checksum](releases/v1.0.4.sha256).

Kho này phân phối các bản build qua **GitHub Releases**. `.gitignore` bỏ qua thư mục build, Library, Temp, Logs và tệp IDE.
