# Trạm 3 · Chi phí và giá (ô 2, phần số)

Cách làm: [docs/05](../docs/05-tram-3-chi-phi-va-gia.md). Mọi số chép từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price`. Chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để in số. Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 6.356 đ/job | cost, B40 |
| Giá sàn (3 ×) | 136.155 đ/ghế/tháng | price, B23 (mỗi job) hoặc B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 157.500 đ/ghế/tháng | price, B29 (một tháng) hoặc B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 140.000 đ/ghế/tháng | price, B6 |
| Biên lãi gộp | 67,58% | price, B21 |
| Ngưỡng sống còn | 35,33% | price, B34 |
| Eval hiện tại | 10% | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,1325 USD | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,1325 USD | cost, B20 |
| Cache tiết kiệm | 0% | cost, B21 |
| Tổng chi phí một tháng | 1.815.396 đ | cost, B38 |
| Chi phí mỗi job thử | 5.403 đ | cost, B39 |

## Biến thể HITL

- Chọn: A
- Lý do (một câu): Khách tự rà soát nội dung khi cần, nên Harbor Docs chỉ chịu 200.000 đồng QA nội bộ mỗi tháng và không phát sinh ca chuyển người khi biên bản chưa được mở.

## Giá trần: chọn cách nào

- Lý do chọn: Trần nhân công là 17.640.000 đồng/tháng (70%), trần giá trị là 6.300.000 đồng/tháng (25%), chênh 11.340.000 đồng. Tôi chọn trần giá trị vì khách có thể đối chiếu lịch họp, thời gian tiết kiệm và đơn giá giờ công. Cả hai cách cùng dựa trên 336 cuộc × 0,5 giờ × 150.000 đồng = 25.200.000 đồng. Tôi chỉ tính phần ghi chép có thể thay thế, giả định mỗi cuộc tiết kiệm đủ 30 phút theo đề B. Cần đo lại thời gian sửa bản nháp khi chạy thử.

Giá cũ 120.000 đồng/ghế cho biên 62,18% nhưng thấp hơn sàn 3 lần chi phí. Tôi chọn 140.000 đồng để giữ giá gần sàn. Gói 40 ghế có 16.000 phút chung, tháng điển hình dùng 15.120 phút nên doanh thu là 5.600.000 đồng, lãi gộp 3.784.604 đồng. Tôi đề xuất thu 150 đồng/phút vượt để bù chi phí biến đổi bình quân 80,38 đồng/phút và hạn chế mức tăng hóa đơn. Mức này thấp hơn khoảng 201 đồng/phút cần để riêng phần vượt đạt biên 60%.

## Ngưỡng sống còn

- Một câu: Tỷ lệ ghế dùng nặng tối đa là 35,33%, hiện tại 10% (4/40 ghế), còn dư 25,33 điểm phần trăm trước khi biên giảm dưới 60%.

Giữ 22 ghế thường, chuyển dần ghế trống thành ghế nặng. Với h ghế nặng, số cuộc họp N = 176 + 40h. Tại ngưỡng, chi phí bằng 40% doanh thu, kể cả phụ phí (xem price!H4:H17).

`600.000 + 3.617,25 × N = 40% × [5.600.000 + 150 × max(0, 45 × N − 16.000)]`

Với 14 ghế nặng, biên còn 60,06%. Ghế thứ 15 kéo biên xuống 59,62%. Khi đó cần đàm phán lại phí vượt hạn mức. Nếu chi phí AI tăng gấp đôi ở mức dùng hiện tại, biên chỉ còn 45,88%.

## Kiểm tra chi phí

- API 1.157.520 đồng, retry 57.876 đồng, hạ tầng 400.000 đồng và QA 200.000 đồng. Đề B tính theo phút và cuộc họp nên cache token không giảm phí.
- 336 cuộc × 85% = 285,6 job hoàn thành kỳ vọng. Excel giữ nguyên số này khi chia, dù bảng tóm tắt hiển thị 286. Chia cho 336 sẽ làm chi phí thấp đi 15%. Sàn mỗi job là 19.069 đồng.
- Nếu tỷ lệ mở hoặc chia sẻ giảm từ 85% xuống 75%, chi phí mỗi job hoàn thành tăng lên khoảng 7.204 đồng. Biên tháng vẫn giữ nguyên nếu số ghế và phút xử lý không đổi.
