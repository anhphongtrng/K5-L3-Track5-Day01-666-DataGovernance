# Báo cáo nhóm · Mổ xẻ một sự cố

- **Nhóm** 666
- **Thành viên** 1 thành viên. Xem [TEAM.md](../../TEAM.md).
- **Ca được giao** Tàu sao Hỏa (Mars Climate Orbiter)

Báo cáo làm theo [Handout 05](../../docs/handouts/05-lab-phieu-mo-xe.md) và [Rubric.md](../../Rubric.md).

## Tóm tắt cho lãnh đạo

Mars Climate Orbiter mất liên lạc khi vào quỹ đạo Sao Hỏa sau khi mô hình dẫn đường dùng dữ liệu xung lực sai đơn vị, còn tín hiệu bất thường đã thấy trong tháng 4 chưa được đưa vào quy trình xử lý chính thức để quyết định có tiếp tục dùng dữ liệu hay không. Từ tín hiệu tháng 4 đến khi xác nhận sai đơn vị ngày 29/09/1999 mất khoảng 5–6 tháng, và một tài liệu lưu tại NASA ghi nhận giá trị tàu là 125 triệu USD. Đề xuất Quản lý dự án vận hành Sao Hỏa ký duyệt kiểm thử đầu cuối đối với dữ liệu xung lực chậm nhất 30 ngày trước khi đưa hệ thống dẫn đường vào vận hành. [NASA I, tr. 14, 17–18, 22](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=14) · [NTRS, mục 2.4, tr. 13](https://ntrs.nasa.gov/api/citations/20010005242/downloads/20010005242.pdf#page=13)

## Dòng thời gian

| Ngày | Sự kiện | Ai thấy hoặc làm | Nguồn |
|---|---|---|---|
| 11/12/1998 | Tàu được phóng. Trong khoảng bốn tháng đầu hành trình, bộ phận dẫn đường chưa dùng các tệp AMD của phần mềm mặt đất để xác định quỹ đạo do các vấn đề về định dạng và dữ liệu tư thế. Báo cáo chưa cho ngày bắt đầu chính xác của lỗi đơn vị. | Nhóm dẫn đường vận hành JPL | [NASA I, tr. 13](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=13), [tr. 17–18](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=17) |
| Tháng 04/1999 | Nhóm bắt đầu dùng các tệp đã sửa định dạng và thấy dữ liệu bất thường trong vòng khoảng một tuần. | Nhóm dẫn đường vận hành JPL | [NASA I, tr. 18](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=18) |
| Xuân–hè 1999 | Sai lệch giữa các kết quả tính quỹ đạo được báo không chính thức. Báo cáo mô tả việc dùng email khi gặp xung đột dữ liệu và nêu quy trình báo bất thường ISA. | Nhóm dẫn đường vận hành JPL | [NASA I, tr. 13](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=13), [tr. 22](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=22) |
| 23/09/1999 | Tín hiệu cuối ghi nhận lúc 09:04:52 UTC trong quá trình đưa tàu vào quỹ đạo Sao Hỏa. Các lần tìm lại tín hiệu đến 25/09 thất bại. | Đội vận hành và theo dõi tàu | [NASA I, tr. 13–14](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=13) |
| 27–29/09/1999 | Ngày 27/09, nhóm dẫn đường trao đổi với kỹ sư tàu về sai lệch. Ngày 29/09, họ xác định dữ liệu xung lực trong tệp AMD được xuất bằng lbf·s. | Nhóm dẫn đường vận hành và kỹ sư tàu | [NASA I, tr. 14](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=14) |
| 10/11/1999 | Ban điều tra công bố báo cáo giai đoạn I. | Ban điều tra sự cố NASA | [NASA I, bìa](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=1) |

Khoảng cách từ lúc dùng được tệp AMD đến khi thấy tín hiệu bất thường là khoảng một tuần. Khoảng cách từ tín hiệu tháng 4 đến khi xác nhận sai đơn vị ngày 29/09 là khoảng 5–6 tháng. Chưa đủ dữ liệu để tính từ ngày lỗi được đưa vào phần mềm. [NASA I, tr. 14, 17–18](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=14)

## Phần A · Phiếu mổ xẻ

| # | Câu hỏi | Trả lời | Bằng chứng |
|---|---|---|---|
| 1 | Tóm tắt sự cố trong một câu | Tàu Mars Climate Orbiter mất liên lạc khi vào quỹ đạo Sao Hỏa sau khi dữ liệu xung lực sai đơn vị làm mô hình dẫn đường đánh giá thấp ảnh hưởng của các lần khai hỏa dỡ mô-men. | [NASA I, tr. 13–14, 16–17](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=13) |
| 2 | Lỗi gì tồn tại? | Phần mềm mặt đất SM_FORCES ghi xung lực vào tệp AMD theo lbf·s, trong khi đặc tả giao tiếp SIS yêu cầu N·s. Phần mềm dẫn đường đọc giá trị theo đơn vị đã quy định, khiến tác động của các lần khai hỏa bị ước tính thấp hơn khoảng 4,45 lần. | [NASA I, tr. 16–17](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=16) |
| 3 | Ai đã thấy, khi nào? | Nhóm dẫn đường vận hành JPL nhận thấy dữ liệu bất thường trong tháng 4/1999. Sai đơn vị chỉ được xác nhận ngày 29/09, sáu ngày sau khi mất tín hiệu. | [NASA I, tr. 14](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=14), [tr. 18](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=18) |
| 4 | Quyết định nào đã không được ra? | Sau khi có sai lệch chưa giải thích giữa các kết quả dẫn đường, cần quyết định chính thức qua ISA liệu tệp AMD có được tiếp tục dùng cho tính toán quỹ đạo hay phải tạm giữ để đối soát độc lập. Báo cáo ghi nhận trao đổi qua email và sai lệch chưa được giải quyết trước khi tàu vào quỹ đạo. | [NASA I, tr. 13](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=13), [tr. 22](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=22) |
| 5 | Vai trò nào lẽ ra phải quyết? | **Data owner · Quản lý dự án Mars Surveyor Operations Project (MSOP)** là chức danh nhóm đề xuất chịu trách nhiệm ký quyết định tiếp tục dùng hay tạm giữ dữ liệu. Quyết định ảnh hưởng cả bên tạo dữ liệu, bên dẫn đường và hoạt động vận hành, nên cần thẩm quyền cấp dự án. NASA mô tả MSOP phụ trách vận hành chuyến bay và phát triển hệ thống vận hành mặt đất. | [NASA I, tr. 9](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=9), [tr. 22–23](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=22) |
| 6 | Kiểu hỏng và dấu hiệu đo được? | **Kiểu 2 · Chính sách không ai thực thi.** Đơn vị đã được quy định trong SIS và quy trình ISA đã có. Có thể đo tỷ lệ dữ liệu xung lực đạt kiểm thử theo giá trị chuẩn và số sai lệch dẫn đường quá ngưỡng chưa có mã ISA. | [NASA I, tr. 16–17](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=16), [tr. 22](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=22), [lab dạng web](../../docs/lab/lab-ngay-1.html#s4) |
| 7 | Thiệt hại theo ba loại | **Trực tiếp:** mất tàu, lấy 125 triệu USD làm mốc giá trị tài sản. **Làm lại:** điều tra, tái tính quỹ đạo và rà lại giao tiếp phần mềm. Ước tính minh họa 10.000–45.000 USD nếu cần 100–300 giờ với đơn giá 100–150 USD/giờ. **Cơ hội bị lỡ:** mất chuỗi quan sát thời tiết và lập bản đồ dự kiến từ tháng 03/2000 đến 01/2002, đồng thời mất phương án chuyển tiếp dữ liệu bằng chính tàu này. NASA dự kiến dùng Mars Global Surveyor thay thế cho chuyển tiếp. Khoản cơ hội được ghi bằng sản phẩm và thời gian, chưa có số liệu để quy đổi ra USD. | [NTRS, mục 2.4, tr. 13](https://ntrs.nasa.gov/api/citations/20010005242/downloads/20010005242.pdf#page=13), [NASA I, tr. 11, 14–15](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=14), [NASA Quick Facts, tr. 6](https://mars.nasa.gov/internal_resources/812/) |

## Phần B · Ba thẻ kiểm soát

Các ngưỡng, tần suất và chi phí dưới đây thuộc kịch bản đề xuất. Để so sánh trên cùng một nhiệm vụ, giả định xác suất xảy ra sự cố cùng loại khi chưa có kiểm soát là 0,01% và mức thiệt hại trực tiếp là 125 triệu USD. Rủi ro kỳ vọng cơ sở là 12.500 USD. Lợi ích ước tính của mỗi thẻ bằng rủi ro cơ sở nhân với tỷ lệ sự cố thẻ đó có thể chặn nếu triển khai riêng. Các lợi ích có thể trùng nhau.

### Thẻ 1 · Kiểm thử đầu cuối đơn vị xung lực

| Mục | Nội dung |
|---|---|
| Đặt ở đâu | Tại bàn giao giữa SM_FORCES của phần mềm mặt đất và mô hình dẫn đường, trước khi duyệt bản phát hành hoặc phiên bản SIS mới. |
| Ngưỡng hoặc điều kiện | Toàn bộ ca thử phải đạt. Trường xung lực phải được đọc theo N·s và sai số tuyệt đối so với giá trị chuẩn độc lập không vượt quá 0,01 N·s trên bộ mẫu cố định. Bộ mẫu gồm ca đổi 1 lbf·s thành khoảng 4,44822 N·s và ca cố tình truyền số chưa đổi. |
| Người ký | Quản lý dự án MSOP ký tiêu chí chấp nhận và biên bản phát hành. |
| Tự động thế nào | Hệ thống kiểm thử đưa bộ mẫu qua phần mềm xuất tệp thật và bộ đọc dẫn đường thật. Hệ thống chặn phát hành nếu có ca sai, thiếu kết quả hoặc ca mẫu sai đơn vị không bị phát hiện. |
| Bằng chứng để lại | Báo cáo kiểm thử có đầu vào, giá trị chuẩn, kết quả thực tế, phiên bản phần mềm và SIS, cùng bản ghi duyệt. |
| Đáng làm không | Chi phí thiết lập 2.000 USD cộng 50 lần × 20 USD là **3.000 USD**. Giả định chặn 90% sự cố cùng loại, lợi ích kỳ vọng **11.250 USD**. Cơ sở kỹ thuật là phát hiện về kiểm thử đầu cuối và việc sử dụng đặc tả giao tiếp. [NASA I, tr. 25](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=25) |

### Thẻ 2 · Đối soát dữ liệu trong vận hành

| Mục | Nội dung |
|---|---|
| Đặt ở đâu | Sau khi nhận tệp AMD và trước khi dùng sự kiện tương ứng để cập nhật quỹ đạo. |
| Ngưỡng hoặc điều kiện | Với sự kiện ghép được và đủ độ nhạy đo, chênh lệch giữa độ lớn thay đổi vận tốc từ AMD và tham chiếu độc lập không vượt quá 20%. Tạm giữ bản ghi khi vượt ngưỡng hoặc thiếu tham chiếu đạt yêu cầu. |
| Người ký | Trưởng nhóm dẫn đường vận hành ký xác nhận kết quả đối soát trước khi mở lại bản ghi bị giữ. |
| Tự động thế nào | Ghép sự kiện AMD với dữ liệu thay đổi vận tốc do tàu ghi. Quy đổi về cùng đơn vị và hệ quy chiếu, tính chênh lệch, gắn cờ cho bản ghi chưa đạt và loại bản ghi đó khỏi luồng cập nhật tự động. |
| Bằng chứng để lại | Mã sự kiện, hai giá trị đối soát, nguồn tham chiếu, chênh lệch, trạng thái tạm giữ và bản ghi ký mở lại. |
| Đáng làm không | Chi phí thiết lập 3.000 USD cộng 50 lần × 40 USD là **5.000 USD**. Giả định chặn 70% sự cố cùng loại, lợi ích kỳ vọng **8.750 USD**. Báo cáo NASA nêu giá trị của việc so sánh với dữ liệu do tàu tạo. [NASA I, tr. 22](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=22) |

### Thẻ 3 · Mở phiếu ISA và chuyển cấp sai lệch chưa xử lý

| Mục | Nội dung |
|---|---|
| Đặt ở đâu | Tại bước rà soát bất thường dẫn đường và trước khi phê duyệt tác vụ dùng kết quả quỹ đạo. |
| Ngưỡng hoặc điều kiện | Mở ISA khi hai lần tính liên tiếp cho cùng sự kiện đều lệch trên 20% so với tham chiếu độc lập đủ độ nhạy. Nếu phiếu chưa có quyết định sau 24 giờ hoặc đến mốc phê duyệt tác vụ sớm hơn, chuyển cấp và chặn phê duyệt tác vụ liên quan. |
| Người ký | Quản lý dự án MSOP ký quyết định đóng phiếu và cho phép sử dụng lại kết quả. |
| Tự động thế nào | Bộ giám sát tạo phiếu từ hai kết quả bất thường, gắn mã sự kiện và tài liệu đối soát, rồi kiểm tra trạng thái ISA trước khi cho phép phê duyệt tác vụ liên quan. |
| Bằng chứng để lại | Mã ISA, dấu thời gian phát hiện và chuyển cấp, kết quả so sánh, quyết định xử lý và chữ ký. |
| Đáng làm không | Chi phí thiết lập 2.500 USD cộng 100 lần × 20 USD là **4.500 USD**. Giả định chặn 40% sự cố cùng loại, lợi ích kỳ vọng **5.000 USD**. Thẻ này dựa vào cảnh báo kịp thời và có biên lợi ích thấp nhất trong kịch bản. [NASA I, tr. 22–23](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf#page=22) |

## Đề xuất của nhóm

Chọn **Thẻ 1** vì chi phí thấp nhất trong ba phương án, **3.000 USD**, và bộ mẫu đầu cuối có thể bắt đúng trường hợp trị số lbf·s được chuyển sang bên đọc mà chưa đổi sang N·s. Với giả định hiệu quả 90%, thẻ hòa vốn khi xác suất sự cố khoảng **0,0027% mỗi nhiệm vụ**. Trước khi dùng để quyết ngân sách, cần xác nhận chi phí triển khai và xác suất từ dữ liệu vận hành. Thẻ 2 và 3 hỗ trợ phát hiện, xử lý sai lệch phát sinh sau khi hệ thống đã vận hành.

| Việc cần làm | Chủ trì (một chức danh) | Hạn đề xuất | Ưu tiên |
|---|---|---|---|
| Chuẩn bị bộ mẫu đúng và sai đơn vị, chạy qua hệ thống xuất và đọc tệp | Trưởng nhóm kiểm thử phần mềm mặt đất | 45 ngày trước vận hành | Cao |
| Ký tiêu chí và biên bản kiểm thử đầu cuối của Thẻ 1 | Quản lý dự án MSOP | 30 ngày trước vận hành | Cao |
| Chạy lại bộ kiểm thử và lưu kết quả | Trưởng nhóm kiểm thử phần mềm mặt đất | Trước mỗi lần phát hành hoặc đổi phiên bản SIS | Cao |
