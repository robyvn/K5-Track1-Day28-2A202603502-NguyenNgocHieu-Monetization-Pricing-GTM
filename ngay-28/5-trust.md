# Trạm 5 · Vì sao họ tin (ô 4)

## Ba câu người duyệt mua luôn hỏi

### 1. AI có bịa không, nói sai với khách thì sao?

Có. Harbor Docs có thể biến một đề xuất thành quyết định hoặc gán nhầm người phụ trách. Con số 85% trong [đề B](../docs/02-ba-bai.md) chỉ đo biên bản được mở hoặc chia sẻ. Chúng tôi chưa có kết quả đánh giá độ chính xác.

Trong đợt thử nghiệm, chúng tôi đề xuất chỉ gửi bản nháp cho điều phối viên. Người này đối chiếu quyết định, người nhận việc và thời hạn với bản ghi, rồi xin chủ trì xác nhận điểm còn mơ hồ trước khi phát hành. Nếu phát hiện lỗi sau khi gửi, điều phối viên dừng chia sẻ bản cũ, báo cho tất cả người nhận trong cùng cuộc trò chuyện Teams và gửi bản đính chính ghi rõ phần thay đổi. Người phụ trách sản phẩm ghi nhận sự cố và kiểm tra lại trước khi cho phép tiếp tục gửi.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Chúng tôi chưa có văn bản xác nhận cách Harbor Docs và từng nhà cung cấp xử lý bản ghi âm, bản chép lời, danh sách người dự, biên bản và nhật ký. Vì vậy, hiện chưa thể cam kết dữ liệu không bị dùng để huấn luyện.

Đề xuất chỉ dùng cuộc họp giả lập đến khi phụ trách bảo mật cung cấp sơ đồ luồng dữ liệu, nơi lưu, thời hạn giữ và điều khoản cấm dùng dữ liệu khách hàng để huấn luyện cho cả dịch vụ chuyển giọng nói và mô hình viết biên bản. Nếu một nhà cung cấp chưa xác nhận, chưa đưa dữ liệu thật qua dịch vụ đó.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Hiện chưa có bằng chứng về vị trí lưu trữ và khả năng xuất dữ liệu khi Harbor Docs ngừng hoạt động. Phương án đề xuất là lưu định kỳ bản sao vào kho do doanh nghiệp quản lý ngay từ ngày đầu, theo quyền truy cập và thời hạn lưu mà doanh nghiệp phê duyệt.

Trước khi triển khai, quản trị viên của khách cần thử tải biên bản PDF, bản chép lời TXT, danh mục cuộc họp CSV và tệp ghi âm được phép lưu từ kho riêng khi đã ngắt kết nối Harbor Docs. Hai bên đối chiếu mã cuộc họp và mở thử từng loại tệp. Điều khoản chấm dứt dịch vụ cần ghi rõ thời hạn bàn giao, xóa bản còn lại và cách xác nhận đã xóa.

## Bộ bằng chứng

Các vai trò và hạn hoàn thành dưới đây là đề xuất cho tình huống giả định.

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Chưa có | Trưởng nhóm QA · 18/12/2026 · Đối chiếu biên bản với bản ghi, báo cáo tỷ lệ đúng theo từng trường và các ca phải hỏi lại chủ trì. |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Phụ trách bảo mật · 21/12/2026 · Lập bảng trách nhiệm khi gửi sai, quyền dừng gửi, luồng dữ liệu và điều khoản huấn luyện của từng nhà cung cấp. |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Chưa có | Trưởng nhóm kỹ thuật · 23/12/2026 · Thử chặn bản chưa duyệt, thu hồi liên kết, gửi đính chính và phục hồi dữ liệu từ kho riêng khi ngắt dịch vụ. |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | [Mô hình Trạm 3](3-cost-price.md) dự kiến lãi gộp 3.784.604 đồng/khách/tháng, biên 67,58%. Đề B nêu tiền mặt đủ chạy 9 tháng nên cần kiểm thử phương án bàn giao trước khi ký năm. |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Chưa có | Phụ trách vận hành · 24/12/2026 · Dựng bảng theo tuần từ [chỉ số Trạm 4](4-channel.md), theo dõi ghế hoạt động, lượt mở hoặc chia sẻ, hồ sơ bị loại và cảnh báo khi có từ 15 ghế dùng nặng trong kịch bản Trạm 3. |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Đã có | Mẫu báo cáo bên dưới đối chiếu phí, mức sử dụng, số ghế bỏ trống và giá trị thời gian dự kiến. |

## Báo cáo tháng gửi người giữ tiền

Kính gửi Giám đốc vận hành, tháng mẫu cho thấy doanh nghiệp vẫn còn hạn mức dùng chung. Đề xuất rà soát các ghế bỏ trống trước khi mua thêm. Số liệu dưới đây lấy từ [đề B](../docs/02-ba-bai.md) và [bảng tính](3-cost-price.xlsx), chưa phải kết quả đo tại khách hàng.

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Phí dịch vụ dự kiến | 5.600.000 đồng | Chi phí tháng của hợp đồng 40 ghế theo giá đề xuất, chưa phát sinh phụ phí. |
| Thời lượng đã dùng | 15.120 / 16.000 phút | Dù còn ghế trống, nhóm dùng nhiều đã tận dụng gần hết quỹ phút chung. Cần theo dõi trước khi cấp thêm quyền dùng. |
| Ghế chưa phát sinh cuộc họp | 14 / 40 ghế | Xác định nhóm cần hướng dẫn hoặc điều chuyển giấy phép trước kỳ gia hạn. |
| Giá trị thời gian có thể tiết kiệm | 25.200.000 đồng | Ước tính theo 336 cuộc × 30 phút × 150.000 đồng/giờ. Cần đo thời gian sửa bản nháp để xác định lợi ích thực tế, chưa thể ghi nhận là tiền lương tiết kiệm được. |
