# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 03
- **Họ tên:** Nguyễn Vũ Long
- **Lớp:** HN-KS26-CNTT3
- **Link repository:** https://github.com/vulong1712/HN-KS26-CNTT3_GDWeb_H01
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://share.gemini.google/s5rhrnD5BF3M

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file meomap/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 1 / 2 thẻ mỗi hàng
- [x] .hero xếp dọc dưới 768px, cùng hàng từ 768px
- [x] Thẻ dọc dưới 768px, nằm ngang từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `img { width: 100%; height: 300px; }` | Ảnh có chiều cao cố định, dễ méo hoặc bị cắt bố cục tại 390px, 768px và 1280px | Dùng `max-width: 100%; height: auto;` để ảnh co giãn theo tỷ lệ |
| 2 | `@media (min-width: 768)` | Thiếu đơn vị `px`, media query không hợp lệ nên `.hero` và `.card` không chuyển sang bố cục ngang từ 768px | Viết `@media (min-width: 768px)` |
| 3 | `@media (min-width: 1024px) { .card { flex-basis: 50%; } }` | Cách đặt breakpoint 1024px không tương thích yêu cầu 390 / 768 / 1280px và chưa quy định rõ thẻ 100% ở mobile/tablet | Thêm `.card { flex-basis: 100%; }` ở base; dùng media 1280px và `flex-basis: calc((100% - 1.25rem) / 2)` để hiển thị 2 thẻ |


## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | 337.5px | Không |
| 768px | 1 | 677.6875px | Không |
| 1280px | 2 | 559.25px | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Không khác yêu cầu ở Mục 4.7: 390px hiển thị 1 thẻ dọc, 768px hiển thị 1 thẻ ngang và 1280px hiển thị 2 thẻ ngang; cả ba bề rộng đều không cuộn ngang.

