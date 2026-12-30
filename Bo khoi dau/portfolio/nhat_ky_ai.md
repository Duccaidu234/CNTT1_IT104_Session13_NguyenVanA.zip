# Nhật ký làm việc với AI (giữ - sửa - loại bỏ)

Mức AI: AI-2 cho phần B (khối Liên hệ, biểu mẫu, chân trang) và phần C (Nâng cao).

| Đoạn mã AI viết | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| Cấu trúc `header`, `main`, `footer` và bố cục liên hệ | Giữ | Đúng thứ tự vùng và giữ container riêng cho từng phần, phù hợp bản giao. | Script kiểm cấu trúc ngữ nghĩa và trực tiếp con của `body`. |
| Quy tắc Flexbox cho `.skill-list` và `.project-list` | Sửa | Hệ số cơ sở ban đầu cần điều chỉnh để trừ chính xác khoảng gap và không tràn hàng. | Script xem ở 390, 768, 1024, 1280 px; 390 px có 2 kỹ năng, 768 px có 3 kỹ năng, 1024/1280 px có 6 kỹ năng. |
| Style `form.contact-form` và các ô nhập | Giữ | Đúng chiều, màu viền, khoảng đệm và vùng cao theo bản giao. | Kích thước ô dự kiến 100% vùng form, cao 47,6 px ở mọi bề rộng. |
| Nội dung tên, dự án và phần giới thiệu | Loại bỏ | Nội dung mẫu của bản vẽ không được giữ nguyên vì trang phải thay bằng thông tin cá nhân. | Mã hiện tại dùng tên và dự án mới thay cho nhân vật hư cấu trong bản giao. |

## Câu lệnh đã gửi AI

làm theo file kiem_tra.py và sửa trang portfolio cho phù hợp với tất cả yêu cầu trong bản bàn giao thiết kế
