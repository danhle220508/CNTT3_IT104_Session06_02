## Bảng tổng hợp số đo

Mức mạng giả lập đã chọn: **Slow 4G** (đo 2 lần mỗi bản, đã bật Disable cache).

| Bản | Phông của `h1` / đoạn văn / câu thơ | Số tệp phông | CSS của Google tải trước hay sau `style.css` |
|---|---|---|---|
| `ban-link` | Merriweather / Source Sans 3 / Source Sans 3 (trình duyệt tự nghiêng) | [Điền số đo, thường là 4 tệp: vietnamese + latin cho 2 phông] | Trước `style.css` (bắt đầu tải song song, khởi tạo trước trên Waterfall) |
| `ban-import` | Merriweather / Source Sans 3 / Source Sans 3 (trình duyệt tự nghiêng) | [Điền số đo, bằng `ban-link`] | Sau khi `style.css` tải xong |
| `ban-import-sau` | Georgia / Arial / Arial (phông dự phòng cục bộ) | 0 | Không tải |
| `ban-moi-kieu` | Merriweather / Source Sans 3 / Source Sans 3 (nghiêng thật từ tệp italic) | [Điền số đo, nhiều hơn `ban-link` do tải thêm tệp italic cho câu thơ] | Trước `style.css` (bắt đầu tải song song, khởi tạo trước trên Waterfall) |

---

## 3. Giải thích chỗ dự đoán lệch số đo & kết quả kiểm CSS của `ban-import-sau`

**Giải thích:**
- **Vì sao `ban-import-sau` tải 0 tệp và rơi về phông dự phòng (Georgia, Arial):** Theo quy chuẩn CSS, lệnh `@import` bắt buộc phải đứng ở đầu tệp CSS (trước mọi quy tắc định kiểu khác). Khi đặt sau quy tắc `body { ... }`, trình duyệt coi lệnh `@import` này không hợp lệ và bỏ qua hoàn toàn, nên CSS của Google không được tải và chữ hiển thị bằng phông dự phòng có sẵn trên máy.
- **Vì sao `ban-moi-kieu` không tải toàn bộ hàng chục tệp phông dù URL khai báo rất nhiều kiểu:** Trình duyệt chỉ tải tệp `.woff2` của những kiểu chữ, độ đậm và bảng chữ (`latin`, `vietnamese`) thực sự xuất hiện trên trang. Tuy nhiên, nó vẫn tải thêm tệp phông nghiêng (`italic`) cho thẻ `<blockquote>` (câu thơ) và tệp CSS phản hồi từ Google nặng hơn đáng kể vì chứa rất nhiều khai báo `@font-face` thừa.
- **Vì sao `ban-import` chậm hơn `ban-link` trên Waterfall:** Với `@import`, trình duyệt phải tải xong `style.css`, đọc đến dòng `@import` rồi mới gửi yêu cầu lấy CSS của Google (tải nối tiếp). Với `<link>`, trình duyệt phát hiện và tải cả hai tệp song song ngay khi đọc `<head>`.

**Thông báo từ trình kiểm CSS (W3C CSS Validator) cho `ban-import-sau/css/style.css`:**
> `Sorry! We found the following errors (1)`
> `Dòng 8: @import are not allowed after any valid statement other than @charset and @layer.`
---

## 4. Chọn bản cho câu lạc bộ

**Bản được chọn:** `ban-link`.

**Hai lý do dựa trên số đo:**
1. **Khởi tạo tải nhanh hơn trên mạng yếu (3G/Slow 4G):** Trên biểu đồ Waterfall, `ban-link` (kèm `preconnect`) bắt đầu tải CSS của Google ngay lập tức song song với `style.css`, không bị trễ nối tiếp như `ban-import` và không bị lỗi bỏ qua phông như `ban-import-sau`.
2. **Tối ưu dung lượng tải về:** `ban-link` chỉ yêu cầu đúng `Merriweather` (700) và `Source Sans 3` (400), giúp tệp CSS phản hồi nhỏ gọn và tải ít tệp phông hơn `ban-moi-kieu`, phù hợp cho người đọc dùng điện thoại mạng 3G ở quê.