# Thiết kế giao diện — Bến thuyền kayak Sóng Lặng (Bài N4)

## 1. Cấu trúc trang

Trang giữ nguyên cấu trúc ngữ nghĩa HTML5 gồm ba vùng chính trong `<body>`:

- `<header class="site-header">`: tên bến thuyền (`Sóng Lặng`).
- `<main>`: tiêu đề `<h1>`, đoạn mô tả ngắn và danh sách `<ul class="tour-list">` chứa đúng 8 thẻ chuyến chèo `<li class="tour-card">`. Mỗi thẻ gồm tiêu đề `<h3>`, đoạn mô tả và giá tiền `.price`.
- `<footer class="site-footer">`: thông tin chính sách hủy chuyến khi có cảnh báo gió mạnh.
- Thư mục `images/`: giữ trống do trang chỉ dùng bố cục chữ và thẻ, không có thẻ `<img>`.

## 2. Hệ thống màu sắc và kiểu chữ

- **Phông chữ:** `'Source Sans 3', Arial, sans-serif` (nhúng Google Fonts độ đậm `400`, `700`).
- **Cỡ chữ:** nội dung gốc `1rem` (`16 px`, giãn dòng `1.6`), tên trang `.site-name` `1.5rem`, tiêu đề `<h1>` `1.75rem` (giãn dòng `1.3`), tiêu đề thẻ `<h3>` `1.125rem`, chân trang `0.875rem`.
- **Bảng màu:**
  - Nền trang (`body`): `#eef5f8`
  - Nền header / footer và màu tiêu đề (`h1`, `h3`): `#0b4f6c`
  - Chữ nội dung chính (`body`): `#1a2a33`
  - Nền thẻ (`.tour-card`): `#ffffff`, viền `1px solid #a9c7d4`, bo góc `8px`
  - Giá tiền (`.price`): `#9a3412`

## 3. Chiến lược bố cục đáp ứng (Mobile-first)

Áp dụng hướng viết ưu tiên điện thoại trước, chỉ dùng `min-width` xếp từ nhỏ đến lớn và không trộn `max-width`:

- **Hộp cha (`.tour-list`):** `display: flex; flex-wrap: wrap; gap: 1rem;` để các thẻ xếp hàng ngang, tự xuống dòng và giữ khoảng cách đều `16 px` cả chiều ngang lẫn chiều dọc. Bỏ `margin-bottom` ở `.tour-card` để tránh cộng dồn lề vào `gap`.
- **Mặc định (dưới `768 px` — 1 cột):** `.tour-card` dùng `flex: 1 1 100%`, xếp 8 hàng × 1 thẻ.
- **Từ `768 px` đến `1023 px` (2 cột):** trong `@media (min-width: 768px)`, đặt `flex: 1 1 45%`. Kiểm tra biên:
  - Ở `768 px` (hộp `736 px`): `45% = 331.2 px`; 2 thẻ + 1 `gap` = `678.4 px <= 736 px` (vừa 2 thẻ); 3 thẻ + 2 `gap` = `1025.6 px > 736 px` (không lọt thẻ thứ 3).
  - Ở `1023 px` (hộp `991 px`): `45% = 445.95 px`; 2 thẻ + 1 `gap` = `907.9 px <= 991 px` (vừa 2 thẻ); 3 thẻ + 2 `gap` = `1369.85 px > 991 px`.
- **Từ `1024 px` trở lên (4 cột):** trong `@media (min-width: 1024px)`, đặt `flex: 1 1 22%`. Kiểm tra biên:
  - Ở `1024 px` (hộp `992 px`): `22% = 218.24 px`; 4 thẻ + 3 `gap` = `920.96 px <= 992 px` (vừa 4 thẻ); 5 thẻ + 4 `gap` = `1155.2 px > 992 px`.
  - Ở `1280 px` (hộp `1248 px`): `22% = 274.56 px`; 4 thẻ + 3 `gap` = `1146.24 px <= 1248 px` (vừa 4 thẻ); 5 thẻ + 4 `gap` = `1436.8 px > 1248 px`.
  - Với mọi màn hình rộng hơn, vì `4 × 22% = 88% < 100%` và `5 × 22% = 110% > 100%` nên luôn giữ đúng 4 cột, không để hở khoảng trống cuối dòng nhờ `flex-grow: 1`.