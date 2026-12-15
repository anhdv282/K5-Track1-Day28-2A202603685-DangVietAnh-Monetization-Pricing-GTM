# Nhật ký hỗ trợ AI

Ghi mỗi lần dùng AI: prompt nào, AI nói gì, bạn **Chấp nhận**, **Từ chối** hay **Một phần**, và vì sao. Mọi con số AI đưa ra, đối chiếu lại bằng công thức trong Sheet; phép tính nào lệch thì ghi vào đây. Không trừ điểm vì dùng AI nhiều, chỉ trừ khi khai thiếu hoặc chép nguyên văn AI mà không kiểm. Xem [ví dụ](../docs/08-tram-6-one-pager-va-nop.md#ai-log).

| Prompt | AI nói | Quyết định | Vì sao |
|---|---|---|---|
| Claude Code soạn bản nháp cả bài (chọn bài A, điền Excel, viết 5 trạm, One-Pager) | Bản nháp đầy đủ, mọi số lấy từ đề bài A và công thức trong file | Một phần | Số trong Excel đã đối chiếu với `scripts/tom_tat.py` và tính tay: chi phí AI có cache 0,0258 USD, tổng tháng 3.823.392đ, ngưỡng 54,9%. Các cam kết ở Trạm 5 (dữ liệu, ngừng hoạt động) là dự kiến, ghi rõ là chưa có trong hợp đồng |
| Tra giá sản phẩm thật cho Trạm 2 (Intercom Fin, Tidio Lyro) | Fin: 0,99 USD mỗi outcome; Tidio: gói Starter 33 USD/tháng 50 hội thoại, Growth từ 63 USD/tháng 100 hội thoại | Một phần | Lấy từ nội dung hai trang giá được đọc ngày 15/12/2026. Bản đọc trang Tidio bị cắt cuối trang, nên cần tự mở link kiểm lại giá và cách tính Lyro trước khi nộp |
| Chọn giá bán 5.800đ và kênh Partner-led | Giá giữa sàn 5.462đ và trần nhân công 6.000đ; Partner-led qua EduManager vì ngân sách CAC gấp 4,0 lần | Chấp nhận | Đã kiểm tab `price` và `channel` đều báo Đạt. Hành lang giá hẹp, cần đo thật ở tháng 1 |
| Cân nhắc giá trần theo giá trị (10–25% của 324 triệu, tức 32,4–81 triệu một tháng) | Trần theo giá trị cho phép giá bán cao hơn nhiều, khoảng 81 triệu | Từ chối | Chủ trung tâm khó tự kiểm vì đăng ký có thể do học thử hay tư vấn viên chứ không riêng do trợ lý; chọn trần theo nhân công (12,6 triệu), giá bán 5.800đ mỗi cuộc |
