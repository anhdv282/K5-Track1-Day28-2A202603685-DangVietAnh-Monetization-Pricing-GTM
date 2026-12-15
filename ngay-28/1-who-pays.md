# Trạm 1 · Ai trả tiền (ô 1)

Cách làm: [docs/03](../docs/03-tram-1-ai-tra-tien.md). Bài đã chọn: **A · Trợ lý tư vấn buổi tối cho trung tâm tiếng Anh** (số liệu là tình huống giả định của đề).

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Nền tảng chatbot AI cho trung tâm tiếng Anh, kết nối Zalo OA và fanpage. | Phần mềm (thuê bao công cụ hằng tháng) | Chủ trung tâm hoặc quản lý marketing | Các nền tảng chatbot có sẵn và phần mềm quản lý như EduManager, giả định: vài trăm nghìn đồng một tháng, chưa tra giá |
| Câu B · nhận một phần việc đang có người làm | Tư vấn viên trực tin nhắn buổi tối và cuối tuần cho trung tâm tiếng Anh: trả lời học phí, lịch khai giảng, đặt lịch học thử, chuyển ca khó cho người. | Nhân sự (quỹ lương tư vấn viên ca tối) | Chủ trung tâm, người đang ký lương hai tư vấn viên | Hai tư vấn viên ca tối, 2 × 9.000.000đ = 18.000.000đ mỗi tháng |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Câu B rơi vào túi nhân sự, nơi trung tâm đã chi 18.000.000đ mỗi tháng cho đúng việc này, nên chủ trung tâm gật đầu bằng cách so với lương chứ không phải xin ngân sách mới. Câu A rơi vào túi phần mềm, nơi mỗi khoản chi thường nhỏ (giả định vài trăm nghìn đồng, chưa tra giá), nên giá mình bán (khoảng 12 triệu một tháng) bị coi là quá đắt so với một công cụ. Người duyệt cả hai trường hợp là chủ trung tâm, nhưng so với lương thì khoản 12 triệu là rẻ hơn 32%, còn so với phần mềm thì là đắt gấp hàng chục lần. Mình không chọn B vì nghe hay mà vì nó dễ chi hơn.

## Lần ngược 4 bước

Cho câu đã chọn.

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Trả lời tin nhắn tư vấn (học phí, lịch khai giảng, kiểm tra trình độ, đặt lịch học thử) từ 18h đến 23h và cuối tuần trên Zalo OA và fanpage. |
| 2. Hôm nay ai làm | 2 tư vấn viên ca tối và cuối tuần của trung tâm. |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | Tiền: 2 × 9.000.000đ = 18.000.000đ mỗi tháng. Khối lượng: 3.000 cuộc tư vấn mỗi tháng, 45% (1.350 cuộc) rơi vào 18h–23h và cuối tuần. Khách mất: tin nhắn trả lời chậm thì phụ huynh sang trung tâm khác; hiện chưa có số đo, ghi là giả định cần đo ở tháng 1. |
| 4. Ai duyệt khoản đó | Chủ trung tâm (người ký bảng lương tư vấn viên). |

## Phạm vi: nói thật

Liệt kê việc người đang làm. Cột 2 ghi đúng một trong hai: `Sản phẩm nhận` hoặc `Vẫn để người`. Thêm dòng nếu cần.

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Trả lời học phí, lịch khai giảng, kiểm tra trình độ | Sản phẩm nhận | Phần lớn trong 70% hội thoại tự xong (2.100 cuộc mỗi tháng) |
| Đặt lịch học thử | Sản phẩm nhận | 180 lịch mỗi tháng trong đề |
| Ca khó, phụ huynh muốn gặp người | Vẫn để người | 900 cuộc (30%) chuyển tư vấn viên của trung tâm |
| Thương lượng giá, ưu đãi, khiếu nại | Vẫn để người | Cần quyền quyết định của trung tâm |
| Chốt đăng ký, thu học phí | Vẫn để người | Sản phẩm chỉ đặt lịch học thử, không thu tiền |

## Định nghĩa một job

- Một job là: một cuộc hội thoại tư vấn mà trợ lý tự xử lý xong, không chuyển người, và khách không hỏi thêm sau câu trả lời cuối (theo kiểu Intercom).

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có. Chủ trung tâm coi một cuộc tư vấn xong là một việc tư vấn viên khỏi phải làm; không phải một lần gọi mô hình (một cuộc có 8 lượt). |
| Đếm tự động được không? Đếm bằng gì? | Được. Log hội thoại: cuộc không có cờ chuyển người và không có tin nhắn của khách trong một khoảng chờ sau câu trả lời cuối (ví dụ 24 giờ). |
| Viết thành câu chặt được không? | Được: "Cuộc hội thoại không chuyển người và khách không hỏi thêm sau câu trả lời cuối." Đơn vị này dùng chung cho `cost` B6, B8 và `price` B5 (một cuộc hội thoại). |
