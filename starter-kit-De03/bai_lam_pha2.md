# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 03
- **Họ tên: Trần Minh Quân**
- **Lớp:CNTT3**
- **Link repository:[github.com/thodantuna-lab/HN-K26-CNTT3_GDWeb_H01](https://github.com/thodantuna-lab/HN-K26-CNTT3_GDWeb_H01)**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):Gemini**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:[share.gemini.google/6xkuGPXRLQT7](https://share.gemini.google/6xkuGPXRLQT7)**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file meomap/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 1 / 2 thẻ mỗi hàng
- [x] .hero xếp dọc dưới 768px, cùng hàng từ 768px
- [x] Thẻ dọc dưới 768px, nằm ngang từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi                               | Hậu quả (ở bề rộng nào, thấy gì)                                                                     | Cách sửa                                        |
| ---- | ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------- |
| 1    | `img { width: 100%; height: 300px; }`           | Ảnh bị ép chiều cao cố định, méo tỷ lệ ở mọi bề rộng.                                          | Dùng `max-width: 100%; height: auto;`.         |
| 2    | `@media (min-width: 768) {`                     | Thiếu đơn vị `px` nên media query không hoạt động ở 768px trở lên.                             | Viết `@media (min-width: 768px)`.              |
| 3    | `.card { flex-basis: 50%; }` trong media 1024px | Với `gap: 1.25rem`, hai thẻ 50% cộng khoảng cách có thể tràn hoặc chỉ còn một thẻ mỗi hàng. | Dùng `flex-basis: calc((100% - 1.25rem) / 2)`. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
| --------- | -------------------------- | ---------------------------------- | ---------------------------- |
| 390px     | 1                          | ~351px                             | Không                       |
| 768px     | 1                          | ~691px                             | Không                       |
| 1280px    | 2                          | ~560px                             | Không                       |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Số đo đạt đúng yêu cầu; không có sai lệch giữa các bề rộng đã kiểm tra.
