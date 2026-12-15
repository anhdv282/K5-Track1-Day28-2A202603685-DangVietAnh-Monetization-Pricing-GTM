# Trạm 5 · Vì sao họ tin (ô 4)

Cách làm: [docs/07](../docs/07-tram-5-vi-sao-ho-tin.md).

## Ba câu người duyệt mua luôn hỏi

### 1. AI có bịa không, nói sai với khách thì sao?

Có thể sai. Để giảm rủi ro, trợ lý chỉ trả lời từ bảng học phí, lịch khai giảng và hướng dẫn do trung tâm cung cấp (phần này nằm trong 4.000 token cố định mỗi lượt); không có thông tin trong đó thì nói "để tư vấn viên liên hệ" và chuyển người, không đoán. Các ca về giá ưu đãi, khiếu nại, hoặc phụ huynh muốn gặp người luôn chuyển cho tư vấn viên. Mỗi tháng đọc lại 5% hội thoại (QA nội bộ, 3 phút một cuộc) để bắt lỗi. Nếu trợ lý nói sai học phí, trung tâm xử lý theo bảng giá chính thức và mình sửa tài liệu; mình chưa có báo cáo eval đo tỷ lệ sai thực tế, đó là việc cần làm ở bảng bên dưới.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Tin nhắn của phụ huynh (tên, số điện thoại, tên con) không được dùng để huấn luyện mô hình. Cam kết này mình sẽ ghi vào hợp đồng; hiện chưa có văn bản chính sách dữ liệu, nên ghi ở bảng dưới là "Chưa có". Dữ liệu chỉ lưu trong log của chính trung tâm để QA, và mình sẽ kiểm xem nhà cung cấp mô hình có tùy chọn tắt dùng dữ liệu để huấn luyện qua API không trước khi ký khách đầu tiên.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Dữ liệu hội thoại và log thuộc về trung tâm. Cam kết: trung tâm xuất toàn bộ hội thoại dạng file bất cứ lúc nào, và nếu mình ngừng hoạt động sẽ báo trước 30 ngày, giao lại dữ liệu rồi xóa bản của mình. Trợ lý nằm trong Zalo OA của trung tâm nên khi ngừng, tư vấn viên nhận lại tin nhắn như cũ. Hiện đây là cam kết dự kiến, chưa có trong hợp đồng.

## Bộ bằng chứng

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Chưa có | Chưa có eval cho sản phẩm này; containment 70% là số của đề. Đặng Việt Anh, 15/01/2027: chạy eval trên 100 hội thoại mẫu, ghi tỷ lệ tự xong và ca chuyển người |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Đặng Việt Anh, 31/12/2026: viết một trang ghi ai chịu khi trợ lý nói sai học phí, và trung tâm có nút tắt trợ lý bất cứ lúc nào |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Chưa có | Đặng Việt Anh, 15/01/2027: luật dừng khi containment tụt dưới 60% (trước ngưỡng 54,9%) thì chuyển toàn bộ cho tư vấn viên |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | 3-cost-price.xlsx: chi phí mỗi cuộc xong 1.821đ, giá 5.800đ, biên lãi gộp 68,6%, ngưỡng sống còn containment 54,9% |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Chưa có | Dashboard Day 27 làm cho sản phẩm khác (Harbor Docs). Đặng Việt Anh, 31/01/2027: dựng bảng theo dõi containment, chi phí mỗi cuộc, biên lãi gộp cho trợ lý này |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Đã có | Bản phác báo cáo tháng bên dưới (số cuộc, giờ tư vấn viên được giải phóng, lịch học thử, tiền so với lương) |

## Báo cáo tháng gửi người giữ tiền

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Số lịch học thử đặt qua trợ lý | 180 lịch | Là đầu vào của doanh thu: 180 × 30% đăng ký × 6.000.000đ |
| Số cuộc trợ lý tự xong, không cần người | 2.100 / 3.000 cuộc (70%) | Cho biết bao nhiêu việc tư vấn viên khỏi phải làm |
| Số giờ tư vấn viên được giải phóng | 2.100 cuộc ≈ vài trăm giờ (ước tính, cần đo) | Cho phép giảm ca tối hoặc dồn người vào ca khó |
| Tiền trả cho trợ lý so với lương ca tối | 12,18 triệu so với 18 triệu | Chủ trung tâm so ngay với lương hai tư vấn viên |
