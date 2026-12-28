
# Trả lời bài N4 — Lưới tám chuyến kayak 1, 2, 4 cột
 ## Phần kiểm tra đạt 39/39

## 1. Bề rộng thẻ `.tour-card` ở 390, 768, 1024, 1280 px

Tệp `css/style.css` đặt `* { box-sizing: border-box; }` và `main { padding: 0 1rem 1rem; }` (`1rem = 16px`). Vì vậy:

- Bề rộng vùng nội dung của hộp `.tour-list` = `bề rộng màn hình - 32 px`.
- Khoảng cách giữa các thẻ là `gap: 1rem` (`16 px`) theo cả hàng và cột.
- Do có `box-sizing: border-box`, viền (`1px`) và vùng đệm (`1rem`) đã nằm bên trong bề rộng của từng thẻ.

| Màn hình | Bề rộng `.tour-list` | Quy tắc áp dụng | Số thẻ / dòng | Phép tính bề rộng thực tế mỗi thẻ | Bề rộng thẻ |
|---|---|---|---|---|---|
| 390 px | 358 px | Mặc định (`flex: 1 1 100%`) | 1 thẻ (8 hàng) | `358 / 1` | **358 px** |
| 768 px | 736 px | `@media (min-width: 768px)` (`flex: 1 1 45%`) | 2 thẻ (4 hàng) | `(736 - 1 × 16) / 2` | **360 px** |
| 1024 px | 992 px | `@media (min-width: 1024px)` (`flex: 1 1 22%`) | 4 thẻ (2 hàng) | `(992 - 3 × 16) / 4` | **236 px** |
| 1280 px | 1248 px | `@media (min-width: 1024px)` (`flex: 1 1 22%`) | 4 thẻ (2 hàng) | `(1248 - 3 × 16) / 4` | **300 px** |

Kết quả đối chiếu với đề: `358 px` ở `390 px` và `360 px` ở `768 px` đều khớp.

## 2. Đặt thử `flex-basis: 50%` ở khối 768 px thì mỗi dòng mấy thẻ, vì sao?

Mỗi dòng chỉ có **1 thẻ** (không xếp được 2 thẻ như thiết kế).

**Nguyên nhân:**
- Ở màn hình `768 px`, vùng chứa `.tour-list` rộng `736 px`.
- Nếu đặt `flex-basis: 50%`, kích thước cơ sở của mỗi thẻ là `50% × 736 = 368 px`.
- Tổng bề rộng cần cho 2 thẻ và 1 khoảng `gap: 1rem` (`16 px`) ở giữa là: `368 + 368 + 16 = 752 px`.
- Vì `752 px > 736 px` (vượt bề rộng hộp chứa) và `.tour-list` bật `flex-wrap: wrap`, trình duyệt đẩy thẻ thứ 2 xuống dòng dưới.
- Nhờ `flex-grow: 1`, thẻ duy nhất còn lại trên mỗi dòng giãn ra lấp kín toàn bộ `736 px`. 
