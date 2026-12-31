# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 09
- **Họ tên:**
- **Lớp:**
- **Link repository:**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://share.gemini.google/GM3bjyIpiC5O

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file khoanhkhac/css/style.css.

- [X] Ảnh co giãn
- [X] Khối thẻ 1 / 2 / 3 thẻ mỗi hàng
- [x] Header xếp dọc dưới 768px, một hàng từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `height: 300px;` (dòng 4) | Mọi bề rộng (320px–1400px): ảnh bị ép cao cố định 300px, méo hoặc cắt/kéo giãn tỉ lệ. | Đổi thành `max-width: 100%; height: auto;` |
| 2 | `@media (min-width: 768)` (dòng 11) | Mọi bề rộng >= 768px: thiếu đơn vị `px` làm media query vô hiệu, `.card` không nhận `flex-basis: 48%` và quy tắc trong khối không áp dụng. | Sửa thành `@media (min-width: 768px)` |
| 3 | `.header-inner` `flex-direction: row` (dòng 7–8) & `column` trong `@media` (dòng 12–13) | Ngược yêu cầu 4.7: < 768px xếp ngang thay vì dọc; >= 768px xếp dọc thay vì 1 hàng như Mục 4.6. | Đặt `flex-direction: column; align-items: stretch;` ở gốc; trong `@media (min-width: 768px)` đặt `flex-direction: row; justify-content: space-between; align-items: center;` |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | | Không |
| 768px | 2 | | Không |
| 1280px | 3 | | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Chưa phát hiện sai lệch.
```[cite: 2, 3, 5]
