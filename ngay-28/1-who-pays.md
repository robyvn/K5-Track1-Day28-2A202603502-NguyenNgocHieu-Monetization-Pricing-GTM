# Trạm 1 · Ai trả tiền (ô 1)

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Harbor Docs là nền tảng AI ghi âm và tạo biên bản họp cho doanh nghiệp, bán theo ghế với hợp đồng năm. | Phần mềm | Giám đốc CNTT | Tính năng ghi biên bản đã có trong bộ phần mềm họp của công ty và chi phí mua thêm từng ghế |
| Câu B · nhận một phần việc đang có người làm | Harbor Docs nhận phần ghi âm, soạn biên bản và gửi cho người dự họp để điều phối viên chỉ cần rà soát nội dung trước khi gửi. | Vận hành | Giám đốc vận hành | Thời gian điều phối viên tự ghi chép, tổng hợp và gửi biên bản |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Với 14 trong 40 ghế không được dùng, bộ phận CNTT có lý do để cắt bớt giấy phép khi gia hạn. Giám đốc vận hành có thể so phí hợp đồng với số giờ ghi chép mà nhóm lấy lại được. Vì vậy, tôi chọn đề xuất chi từ ngân sách vận hành và dùng số biên bản thực sự được mở hoặc chia sẻ để chứng minh mức sử dụng. Giờ tiết kiệm chỉ có giá trị khi nhóm dùng được cho việc khác.

Đề B chưa nêu cơ cấu duyệt chi. Tôi giả định hai giám đốc trên có quyền duyệt ngân sách tương ứng vì họ quản lý chi phí phần mềm và thời gian làm việc của nhóm. Hợp đồng vẫn cần qua khâu kiểm tra an toàn và mua sắm.

## Lần ngược 4 bước

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Sau mỗi cuộc họp, tổng hợp nội dung đã thống nhất thành biên bản và gửi cho người tham dự. |
| 2. Hôm nay ai làm | Giả định trưởng nhóm giao cho điều phối viên dự họp ghi chép và gửi bản tổng hợp vì người này theo dõi công việc sau họp. |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | Theo [đề B](../docs/02-ba-bai.md), mỗi cuộc họp có thể tiết kiệm khoảng 30 phút ghi chép với đơn giá 150.000 đồng/giờ. Phần công có thể tiết kiệm tương đương 0,5 × 150.000 = 75.000 đồng/cuộc. Đây là giá trị thời gian ước tính, chưa phải khoản giảm chi lương. |
| 4. Ai duyệt khoản đó | Giám đốc vận hành duyệt chi từ ngân sách vận hành của nhóm sau khi đối chiếu thời gian tiết kiệm với phí hợp đồng năm. |

## Phạm vi: nói thật

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Xác nhận cuộc họp được phép ghi âm | Vẫn để người | Chủ trì xin đồng ý và xác định ai được nhận biên bản. |
| Ghi âm và chuyển lời nói thành văn bản | Sản phẩm nhận | Harbor Docs xử lý bản ghi sau cuộc họp. |
| Soạn biên bản | Sản phẩm nhận | Tạo bản nháp từ nội dung cuộc họp. |
| Kiểm tra quyết định, người phụ trách và thời hạn | Vẫn để người | Điều phối viên hỏi lại chủ trì nếu nội dung chưa rõ. |
| Gửi biên bản cho người tham dự | Sản phẩm nhận | Giả định quy trình cho phép người phụ trách rà soát trước khi gửi. |
| Theo dõi việc thực hiện các quyết định | Vẫn để người | Trưởng nhóm đôn đốc và xác nhận kết quả. |

## Định nghĩa một job

- Một job là: Một cuộc họp có biên bản do Harbor Docs gửi và được ít nhất một người dùng của khách hàng mở hoặc chia sẻ, mỗi cuộc họp chỉ tính một lần.

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có. Nhóm có biên bản để tra cứu hoặc chuyển tiếp mà không phải tự soạn từ đầu. Lượt mở hoặc chia sẻ là dấu hiệu sử dụng, chưa chứng minh biên bản chính xác. |
| Đếm tự động được không? Đếm bằng gì? | Đề xuất ghi nhật ký gửi, mở và chia sẻ gắn với mã cuộc họp và tài khoản khách hàng. Với các cuộc họp trong tháng, đếm số mã khác nhau có sự kiện mở hoặc chia sẻ sau khi gửi. Loại lượt mở tự động. |
| Viết thành câu chặt được không? | Một cuộc họp có nhiều lượt mở và chia sẻ vẫn tính một job hoàn thành. Nếu chỉ gửi mà chưa ai mở hoặc chia sẻ thì chỉ tính là job thử. Theo đề B, tỷ lệ hoàn thành dự kiến là 85%. |
