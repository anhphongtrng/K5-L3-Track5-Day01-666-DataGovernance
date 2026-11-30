# Vòng 1 · Ai quyết định? (cá nhân, rồi so theo cặp · 7 phút)

> **Ví dụ hư cấu.** CaseCo là công ty giả lập; mọi tên, số liệu trong tờ này là hư cấu.

Với mỗi thẻ, ghi: **(a)** quyết định nằm trong việc này là gì, **(b)** governance hay management, **(c)** ai nên quyết.

Bài kiểm tra một dòng: *việc này đặt ra điều phải làm, hay thi hành điều đã được đặt ra?*

| # | Thẻ | (a) Quyết định bên trong | (b) G hay M | (c) Ai nên quyết |
|---|---|---|---|---|
| 1 | Data Engineering muốn đổi tên một cột trong bảng giá cước cho thống nhất cách đặt tên trong kho dữ liệu. | Đổi tên cột nội bộ thế nào để áp dụng quy ước đặt tên đã có? | M, vì đây là thực hiện quy ước kỹ thuật. | Data Engineering, với vai trò custodian, quyết cách triển khai. |
| 2 | Một đối tác bảo hiểm xin dữ liệu chuyến đi của khách để thiết kế gói bảo hiểm chuyến đi. | Có cho phép đối tác dùng dữ liệu chuyến đi để thiết kế bảo hiểm không? Nếu có, họ được nhận trường dữ liệu nào? | G, vì đây là quyết định cho bên ngoài dùng dữ liệu vào mục đích cụ thể. | Owner của dữ liệu chuyến đi quyết định sau khi tham vấn người phụ trách quyền riêng tư. |
| 3 | Data Engineering xóa log ứng dụng cũ hơn 2 năm để tiết kiệm dung lượng. Con số 2 năm do chính nhóm này chọn. | Log ứng dụng cần được giữ bao lâu trước khi xóa? | G, vì thời hạn lưu giữ là một quy tắc. | Owner của dữ liệu log ứng dụng phê duyệt thời hạn sau khi tham vấn bên liên quan. |
| 4 | Nhóm Định giá muốn huấn luyện lại mô hình gợi ý giá giờ cao điểm bằng dữ liệu chuyến đi 6 tháng gần nhất. | Có cho phép dùng dữ liệu chuyến đi trong 6 tháng gần nhất để huấn luyện lại mô hình gợi ý giá không? | G khi phạm vi sử dụng này cần được phê duyệt. | Owner của dữ liệu chuyến đi duyệt phạm vi sử dụng. Nhóm Định giá chạy huấn luyện theo phạm vi đã duyệt. |
| 5 | Nhóm Phân tích kinh doanh muốn công bố dashboard doanh thu theo kênh bản mới cho ban điều hành. | Có duyệt dashboard mới làm nguồn số liệu chính thức cho ban điều hành không? | G, vì đây là phê duyệt nguồn số liệu chính thức. | Owner của dữ liệu doanh thu theo kênh phê duyệt. Nhóm Phân tích kinh doanh công bố bản đã duyệt. |

Sau khi thời hạn ở thẻ 3 được phê duyệt, chạy tác vụ xóa log theo lịch là **Management**.

Thẻ 1 giả định tên cột chỉ dùng nội bộ. Nếu thay đổi ảnh hưởng đến cam kết với hệ thống đang dùng bảng, việc phê duyệt thay đổi đó thuộc **Governance**. Ở thẻ 4, nếu mục đích và phạm vi dữ liệu đã được duyệt, lần chạy huấn luyện là **Management**. Ở thẻ 5, chỉnh giao diện theo quy trình đã duyệt cũng là **Management**.
