# Hướng dẫn tùy biến *Cánh Đồng Bồ Công Anh Bốn Mùa*

Trang web dùng trực tiếp bức ảnh cánh đồng bồ công anh đêm trăng ([meadow-bg.jpg](assets/meadow-bg.jpg)) làm nền toàn cảnh `16:9` và phủ hiệu ứng gió thổi, lá thu rơi, tuyết mùa đông, đom đóm cùng nhạc nền YouTube (`Firefly Wedding - Koichi Sato`).

## 1. Cấu trúc thư mục
```text
bo-cong-anh/
├── index.html
└── assets/
    ├── meadow-bg.jpg        (ảnh nền cánh đồng bồ công anh chính)
    ├── bgm.mp3              (tùy chọn: file nhạc mp3 riêng nếu muốn phát tức thì không qua YouTube)
    └── memories/            (tùy chọn: ảnh hoặc video ngắn cho 4 bong bóng Xuân / Hạ / Thu / Đông)
        ├── 1.mp4  (hoặc 1.jpg)  -> Kí ức Mùa Xuân
        ├── 2.mp4  (hoặc 2.jpg)  -> Kí ức Mùa Hạ
        ├── 3.mp4  (hoặc 3.jpg)  -> Kí ức Mùa Thu
        └── 4.mp4  (hoặc 4.jpg)  -> Kí ức Mùa Đông
```

- Nếu chưa thả file vào `assets/memories/`, web vẫn tự vẽ khung minh họa động tương ứng từng mùa.
- Để sửa câu chữ, tiêu đề hoặc lời nhắn kết thúc, mở `bo-cong-anh/index.html` và chỉnh trực tiếp phần `const CONFIG = { ... }`.
