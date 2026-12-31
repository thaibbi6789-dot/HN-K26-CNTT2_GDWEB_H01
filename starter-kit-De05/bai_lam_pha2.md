# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 05
- **Họ tên:HÀ GIA THÁI**
- **Lớp:CNTT2**
- **Link repository:https://github.com/thaibbi6789-dot/HN-K26-CNTT2_GDWEB_H01/blob/main/starter-kit-De05/bai_lam_pha2.md**
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):**
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file codenhi/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 2 / 2 thẻ mỗi hàng
- [x] Cột bên xếp dưới/trên nội dung dưới 1024px, cùng hàng từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | 	img { width: 100%; height: 300px; }|Ở mọi bề rộng, ảnh có thể bị kéo giãn hoặc bóp méo, không giữ đúng tỉ lệ ban đầu. |img { max-width: 100%; height: auto; } |
| 2 | .layout { flex-direction: row; }|Dưới 1024px, sidebar nằm bên cạnh nội dung khiến trang bị chật, không đúng yêu cầu. |flex-direction: column;, từ 1024px dùng flex-direction: row;. |
| 3 |@media (min-width: 768) |Từ 768px trở lên, trình duyệt không nhận truy vấn media nên các thẻ không chuyển thành 2 thẻ mỗi hàng. |@media (min-width: 768px). |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px |1 |350 | không|
| 768px |2|322 |không |
| 1280px |2 |402 | không|

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

(Viết 1-2 câu – xoá dòng này)
