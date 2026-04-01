# Smart Motor Chatbot

Hệ thống điều khiển motor ba pha thông minh bằng chatbot giọng nói.

## Thành phần phần cứng
- ESP32
- Màn hình TFT
- Mic I2C
- Biến tần (VFD)
- RS485
- Motor ba pha

## Tính năng
- Nhận diện giọng nói tiếng Việt
- Điều khiển bật/tắt motor
- Hiển thị trạng thái trên màn hình TFT
- Giao tiếp 2 chiều với chatbot

## Lệnh điều khiển
- "Bật motor" - Bật motor
- "Tắt motor" - Tắt motor
- "Dừng" - Dừng motor ngay lập tức
- "Trạng thái" - Kiểm tra trạng thái motor

## Hướng dẫn cài đặt
1. Clone repository
2. Mở Arduino IDE
3. Upload code lên ESP32
4. Nói lệnh qua mic I2C