# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 03
- **Họ tên:** Hoa Việt Hoàng
- **Lớp:** CNTT3
- **Link repository:** https://github.com/kenshin-8/HN-K26-CNTT3_GDWeb_H01.git
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** ChatGPT
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:** https://chatgpt.com/share/6b35c1f9-bcdc-83ec-bf98-91da56b23401

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file meomap/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 1 / 2 thẻ mỗi hàng
- [x] .hero xếp dọc dưới 768px, cùng hàng từ 768px
- [x] Thẻ dọc dưới 768px, nằm ngang từ 768px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 |Dòng 3: height: 300px; |Ở các kích thước màn hình khác nhau, ảnh bị ép chiều cao 300px, làm méo ảnh và mất tỉ lệ ban đầu. |Đổi thành height: auto; và max-width: 100%;. |
| 2 |Dòng 19: @media (min-width: 768) |Thiếu đơn vị px khiến media query không hợp lệ. Từ 768px trở lên, Hero và thẻ dịch vụ không chuyển sang bố cục ngang như yêu cầu. |Sửa thành @media (min-width: 768px). |
| 3 |Dòng 35: flex-basis: 50%; |Từ 1024px, hai thẻ chiếm tổng 100% chiều rộng, chưa tính khoảng cách gap, khiến thẻ có thể bị đẩy xuống hàng hoặc tràn bố cục. |Đổi thành flex-basis: 48%;. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px |1 |351ox |không |
| 768px |1 |691px |không |
| 1280px |2 |547px |không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân: không có sai lệch

(Viết 1-2 câu – xoá dòng này)
