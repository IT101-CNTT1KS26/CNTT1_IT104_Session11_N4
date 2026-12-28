# Nhật ký thực hiện — Bài N4 (IT104)

- **Sinh viên:** Văn Hữu Luân (lớp HCM-KS26-CNTT1)
- **Ngày thực hiện:** 28/12/2026
- **Bài tập:** N4 — Lưới tám chuyến kayak 1, 2, 4 cột (Bến thuyền kayak Sóng Lặng)

## 1. Các việc đã làm

1. Đọc yêu cầu `de_bai.md`, kiểm tra cấu trúc HTML `starter/index.html` (giữ nguyên toàn bộ HTML, không chỉnh sửa).
2. Cập nhật `starter/css/style.css`:
   - Chuyển `.tour-list` sang Flexbox (`display: flex`, `flex-wrap: wrap`, `gap: 1rem`).
   - Xóa `margin-bottom: 1rem` ở `.tour-card` và đặt `flex: 1 1 100%` cho giao diện điện thoại mặc định.
   - Bổ sung `@media (min-width: 768px)` đặt `.tour-card { flex: 1 1 45%; }` (2 cột).
   - Bổ sung `@media (min-width: 1024px)` đặt `.tour-card { flex: 1 1 22%; }` (4 cột).
3. Viết `tra_loi.md` (tính bề rộng thẻ ở 390, 768, 1024, 1280 px và giải thích trường hợp `flex-basis: 50%` ở 768 px) và `thiet_ke.md`.

## 2. Lỗi gặp phải và cách xử lý

- **Lỗi terminal khi chạy kiểm tự động:** `[Errno 2] No such file or directory: .../Downloads/N4/N4/starter/kiem_tra.py` do đang đứng trong thư mục `starter/` trong khi tệp `kiem_tra.py` nằm ở thư mục `N4/N4/` bên trên.
- **Cách khắc phục:** Di chuyển vào đúng thư mục `N4/N4` (cạnh thư mục `cong_cu/`) rồi chạy `python kiem_tra.py`.
- **Tránh lỗi rớt cột ở Flexbox:** Không dùng `flex-basis: 50%` (ở 768 px) hay `25%` (từ 1024 px) vì phải chừa chỗ cho `gap: 1rem` (`16 px`); chọn `45%` và `22%` kết hợp `flex-grow: 1` để các thẻ lấp kín dòng và rộng bằng nhau.

## 3. Tự kiểm tra trước khi nộp

- Kiểm cấu trúc bằng `python kiem_tra.py` trong `N4/N4/`.
- Kiểm tra cú pháp tại W3C HTML Validator (`validator.w3.org/nu/`) và W3C CSS Validator (`jigsaw.w3.org/css-validator/`).
- Mở `starter/index.html` bằng DevTools (F12), đối chiếu bố cục và bề rộng thẻ ở 390 px, 768 px, 1024 px, 1280 px với ảnh mẫu `mau/mau_390.png`, `mau/mau_768.png`, `mau/mau_1280.png` và đảm bảo không cuộn ngang.