# Vòng 2 · Một dòng RACI (cá nhân · 7 phút)

> **Ví dụ hư cấu.** CaseCo là công ty giả lập; mọi tên, số liệu trong tờ này là hư cấu.

Quyết định: **"Đổi công thức tính giá cước."** Điền R, A, C hoặc I. Mỗi bên một chữ, kèm một dòng lý do.

R = người làm · A = người chịu trách nhiệm giải trình và ký · C = được hỏi ý kiến trước · I = được báo sau.

| Bên | R, A, C hay I | Vì sao |
|---|---|---|
| Nhóm Định giá | R | Soạn công thức và hệ số mới, rồi trình phương án để phê duyệt. |
| Trưởng khối Vận hành | A | Ký duyệt công thức mới và chịu trách nhiệm về quyết định thay đổi giá cước. |
| Data Engineering | I | Nhận thông báo về bảng giá đã duyệt và ngày áp dụng để nạp theo lịch mỗi đêm. |
| Đội ứng dụng đặt xe | C | Kiểm tra trước khi duyệt xem công thức mới có thể làm ứng dụng báo giá sai cho khách trong trường hợp nào. |

Phân vai này giả định quy trình nạp bảng giá mỗi đêm vẫn chạy như cũ. Nếu công thức mới đòi hỏi đổi cấu trúc bảng hoặc cách nạp dữ liệu, cần hỏi ý kiến Data Engineering trước khi duyệt.

**Xong sớm:** ai là A của quyết định "đổi cách tính doanh thu của một kênh" trong bảng doanh thu theo kênh?

**Đề xuất A là Trưởng khối Tài chính.** Hồ sơ CaseCo đặt nhóm Phân tích kinh doanh trong Khối Tài chính và giao nhóm này viết cách tổng hợp doanh thu. Nếu được giao quyền phê duyệt định nghĩa doanh thu, Trưởng khối Tài chính sẽ ký thay đổi. Nhóm Phân tích kinh doanh soạn và kiểm tra cách tính mới.
