# Trạm 3 · Chi phí và giá (ô 2, phần số)

Cách làm: [docs/05](../docs/05-tram-3-chi-phi-va-gia.md). Mọi số chép từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price`. Chạy `python3 scripts/tom_tat.py` để in số. Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.821 đ | cost, B40 |
| Giá sàn (3 ×) | 5.462 đ | price, B23 (mỗi job) hoặc B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 12.600.000 đ một tháng, 6.000 đ mỗi cuộc | price, B29 (một tháng) hoặc B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 5.800 đ | price, B6 |
| Biên lãi gộp | 68,6% | price, B21 |
| Ngưỡng sống còn | 54,9% | price, B34 |
| Eval hiện tại | 70,0% | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,0500 | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,0258 | cost, B20 |
| Cache tiết kiệm | 48,4% | cost, B21 |
| Tổng chi phí một tháng | 3.823.392 đ | cost, B38 |
| Chi phí mỗi job thử | 1.274 đ | cost, B39 |

Chia nhầm cho job thử sẽ thấp hơn thực tế 30,0% (cost B41).

## Biến thể HITL

- Chọn: A
- Lý do (một câu): Tư vấn viên của trung tâm tự xử lý 900 ca chuyển người (họ đã được trả lương rồi), mình chỉ gánh QA nội bộ 450.000đ; nếu nhận cả phần đó (biến thể B) thì chi phí lên 9.223.392đ, giá sàn 13.176đ mỗi cuộc, vượt giá trần 6.000đ nên không bán được ở mức giá này.

## Giá trần: chọn cách nào

- Lý do chọn: Theo nhân công ra 9,0–12,6 triệu một tháng (6.000đ mỗi cuộc ở mức cao), theo giá trị ra 32,4–81,0 triệu (180 lịch × 30% × 6.000.000đ = 324 triệu giá trị, lấy 10–25%); chênh khoảng 6 lần. Chọn nhân công vì chủ trung tâm biết rõ lương tư vấn viên của mình và tự kiểm được ngay, còn giá trị đăng ký không chắc là nhờ trợ lý. Giá bán 5.800đ nằm giữa sàn 5.462đ và trần 6.000đ, hành lang hẹp (sàn chỉ thấp hơn giá bán 6%), nên phải giữ chi phí ổn định.

## Ngưỡng sống còn

- Một câu: Containment tối thiểu để biên lãi gộp đạt 60% ở giá 5.800đ là 54,9% (= 3.823.392 ÷ 0,4 ÷ (5.800 × 3.000)); eval hiện tại 70% nên còn dư 15,1 điểm, chưa dưới ngưỡng; nếu tụt xuống thì ưu tiên tăng containment trước (eval Day 21), vì tăng giá thì vượt trần 6.000đ và đổi sang biến thể B thì thua lỗ.
