## Bảng tổng hợp số đo

Mức mạng giả lập đã chọn: **Slow 4G** (đo 2 lần mỗi bản, đã bật Disable cache).

| Bản | Phông của `h1` / đoạn văn / câu thơ | Số tệp phông | CSS của Google tải trước hay sau `style.css` |
|---|---|---|---|
| `ban-link` | Merriweather / Source Sans 3 / Source Sans 3 (trình duyệt tự nghiêng) | 4 | Trước `style.css` (bắt đầu tải song song, khởi tạo trước trên Waterfall) |
| `ban-import` | Merriweather / Source Sans 3 / Source Sans 3 (trình duyệt tự nghiêng) | 4 | Sau khi `style.css` tải xong |
| `ban-import-sau` | Georgia / Arial / Arial (phông dự phòng cục bộ) | 0 | Không tải |
| `ban-moi-kieu` | Merriweather / Source Sans 3 / Source Sans 3 (nghiêng thật từ tệp italic) | 6 | Trước `style.css` (bắt đầu tải song song, khởi tạo trước trên Waterfall) |

---

## 3. Giải thích chỗ dự đoán lệch số đo & kết quả kiểm CSS của `ban-import-sau`

**Giải thích:**
- **Vì sao `ban-import-sau` tải 0 tệp và rơi về phông dự phòng (Georgia, Arial):** Theo quy chuẩn CSS, lệnh `@import` bắt buộc phải đứng ở đầu tệp CSS (trước mọi quy tắc định kiểu khác). Khi đặt sau quy tắc `body { ... }`, trình duyệt coi lệnh `@import` này không hợp lệ và bỏ qua hoàn toàn, nên CSS của Google không được tải và chữ hiển thị bằng phông dự phòng có sẵn trên máy.
- **Vì sao `ban-moi-kieu` không tải toàn bộ hàng chục tệp phông dù URL khai báo rất nhiều kiểu:** Trình duyệt chỉ tải tệp `.woff2` của những kiểu chữ, độ đậm và bảng chữ (`latin`, `vietnamese`) thực sự xuất hiện trên trang. Tuy nhiên, nó vẫn tải thêm 2 tệp phông nghiêng (`italic`) cho thẻ `<blockquote>` (câu thơ) khiến tổng số tệp tăng từ 4 lên 6, đồng thời tệp CSS phản hồi từ Google nặng hơn đáng kể vì chứa nhiều khai báo `@font-face` thừa.
- **Vì sao `ban-import` chậm hơn `ban-link` trên Waterfall:** Với `@import`, trình duyệt phải tải xong `style.css`, đọc đến dòng `@import` rồi mới gửi yêu cầu lấy CSS của Google (tải nối tiếp). Với `<link>`, trình duyệt phát hiện và tải cả hai tệp song song ngay khi đọc `<head>`.

**Thông báo từ trình kiểm CSS (W3C CSS Validator) cho `ban-import-sau/css/style.css`:**
> `Sorry! We found the following errors (1)`
> `Dòng 8: @import are not allowed after any valid statement other than @charset and @layer.`

---

## 4. Chọn bản cho câu lạc bộ

**Bản được chọn:** `ban-link`.

**Hai lý do dựa trên số đo:**
1. **Tải ít tệp phông hơn trên mạng yếu:** Theo số đo ở thẻ Network (lọc Font, mức mạng Slow 4G), `ban-link` chỉ tải **4 tệp** phông (2 tệp `vietnamese` + `latin` cho Merriweather 700 và 2 tệp cho Source Sans 3 400), ít hơn `ban-moi-kieu` (**6 tệp**, do tải thêm 2 tệp phông nghiêng chỉ để vẽ một câu thơ), giúp tiết kiệm dữ liệu cho người đọc dùng điện thoại 3G ở quê.
2. **Thứ tự tải trên Waterfall nhanh hơn và hiển thị đúng phông:** Trên cột Waterfall, `ban-link` khởi tạo tải CSS của Google **trước và song song** với `style.css`, tránh bị trễ nối tiếp do phải đợi `style.css` tải xong như `ban-import`, đồng thời không bị lỗi tải **0 tệp** và rơi về phông dự phòng (Georgia, Arial) như `ban-import-sau`.