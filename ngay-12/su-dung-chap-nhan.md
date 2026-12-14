# Sử dụng chấp nhận được · chu trình 2

> Đọc `du-lieu/tinh-huong-su-dung.csv` và `du-lieu/cong-cu-genai.csv`. Với mỗi tình huống: dữ liệu thuộc lớp nào
> (`CONG_KHAI`, `NOI_BO`, `MAT`, `HAN_CHE`, như Ngày 5), và quyết định `DUOC`, `KHONG` hay `CO_DIEU_KIEN`.
> Rồi viết một quy tắc kiểm được, gắn với lớp dữ liệu. Chạy `python3 scripts/kiem_su_dung.py`.

| Tình huống | Lớp dữ liệu | Quyết định | Lý do |
|---|---|---|---|
| S1 | CONG_KHAI | DUOC | Nội dung chương trình CASE12 đã đăng trên website thuộc lớp CONG_KHAI, nằm trong mức cao nhất CC1 được duyệt và không chứa dữ liệu cá nhân hay nội bộ. |
| S2 | MAT | KHONG | Mã nguồn thuật toán ghép chuyến là tài sản sở hữu trí tuệ lớp MAT; CC1 chỉ duyệt tới CONG_KHAI, không có hợp đồng và có thể dùng nội dung để huấn luyện. |
| S3 | MAT | CO_DIEU_KIEN | Phiếu chứa dữ liệu cá nhân khách hàng (họ tên, SĐT) thuộc lớp MAT, vượt trần NOI_BO của CC2 và máy chủ CC2 ở nước ngoài; chỉ được dùng CC2 nếu đã ẩn danh/xóa sạch PII trước, hoặc chuyển sang CC3 / hỏi DPO duyệt theo Luật 91/2025/QH15. |
| S4 | NOI_BO | DUOC | Ghi chú họp nội bộ không chứa dữ liệu cá nhân thuộc lớp NOI_BO, nằm trong mức cao nhất CC2 đã ký hợp đồng (không huấn luyện, có DPA). |
| S5 | MAT | DUOC | Bảng doanh thu theo quận chưa công bố thuộc lớp MAT, nằm trong mức cao nhất CC3 được duyệt (hạ tầng CaseCo tại Việt Nam, có nhật ký và phân quyền theo vai trò). |
| S6 | HAN_CHE | KHONG | Ảnh căn cước công dân và lý lịch tư pháp là dữ liệu cá nhân nhạy cảm thuộc lớp HAN_CHE, vượt trần MAT của CC3; không được đưa vào công cụ AI này. |

- Quy tắc của nhóm cho chatbot công cộng: Chỉ được đưa dữ liệu lớp CONG_KHAI (nội dung đã đăng công khai trên website hoặc kênh chính thức của CaseCo) vào chatbot công cộng (CC1); cấm tuyệt đối đưa dữ liệu lớp NOI_BO, MAT, HAN_CHE như mã nguồn, tài liệu họp, số liệu chưa công bố hoặc dữ liệu cá nhân của khách hàng và nhân viên.
