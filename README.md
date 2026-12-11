# Hành Trình 36 Cửa Đền — Game Live TikTok 60 Phút (Map 36 Điểm + Đuổi Hình / Thổi Mây / Văn Chầu)

Web game tĩnh 100% độc lập (0đ, không cần build), tách biệt hoàn toàn với hệ thống web ADELA và `daomau.adela.com.vn`.

## 1. Cách chơi cuốn suốt 60 phút
- **Mở đầu live:** Hiện trọn **Bản Đồ Hành Trình 36 Cửa Đền** chia làm 4 Miền tăng dần độ khó (Miền 1 Khởi Hành 1–9 → Miền 2 Thoải Phủ 10–18 → Miền 3 Nhạc Phủ 19–27 → Miền 4 Đỉnh Thiêng 28–36). Nhân vật Hành Giả đứng tại Điểm 1.
- **Vòng lặp từng đền:** Host Quỳnh bấm **Bước tới Đền tiếp theo** → nhân vật trượt mượt trên bản đồ tới điểm đền mới → Cửa Đền bật mở ra bảng thử thách (Đuổi Hình Bắt Chữ · Thổi Mây Thả Tim · Điền Chữ Văn Chầu · Soi Lỗi Mâm Lễ).
- **Chốt đền & Tiến tới đích 36/36:** Cả phòng bình luận đúng hoặc hết 45 giây → mở đáp án + 1 dòng tích văn hóa → điểm đền đó thắp sáng đèn vàng trên bản đồ → nhân vật bước tiếp tới đền sau. Phá đảo 36/36 điểm hiện **Bảng Vàng Top 5 Thổ Địa Cửa Đền**!

## 2. Triển khai Cloudflare Pages (30 giây)
1. Kéo thả toàn bộ file trong repo này lên 1 project mới trên **Cloudflare Pages** (không cần build command).
2. Mở 2 đường dẫn khi live:
   - Màn phát TikTok LIVE 9:16 (OBS / TikTok LIVE Studio): `https://<domain>/` (phím `S` ẩn/hiện đường căn Safe Zone, phím `M` xem Bản Đồ 36 Điểm, `Space` mở đền/tạm dừng, `N` bước sang đền tiếp).
   - Bảng điều khiển riêng của Host Quỳnh: `https://<domain>/admin.html` (đồng bộ 0ms, có nút nối Auto TikFinity `ws://localhost:21213/` + đầy đủ nút bấm tay dự phòng).
