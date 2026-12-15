# Trạm 2 · Đếm cái gì (ô 2)

Cách làm: [docs/04](../docs/04-tram-2-dem-cai-gi.md).

## Chấm hai trục

Theo thực tế hôm nay, không theo kế hoạch.

| Trục | Mức (Thấp / Trung bình / Cao) | Bằng chứng (eval Day 21, log, …) |
|---|---|---|
| Attribution: đo được việc xong là nhờ AI không? | Cao | Một cuộc "xong" là do trợ lý tự trả lời không chuyển người, đo được trực tiếp từ log (cờ chuyển người, khách có hỏi thêm không). Chưa đạt Cao cho kết quả xa hơn như đăng ký khóa học, vì còn học thử và tư vấn viên can thiệp. Giả định: containment 70% là số của đề, sẽ đo bằng eval Day 21 và chạy thử |
| Autonomy: AI tự làm từ đầu tới cuối, hay cần người? | Trung bình | 70% cuộc tự xong; 30% (900 cuộc) vẫn cần tư vấn viên. Có cơ chế chuyển người nên chưa thể nói là hoàn toàn tự chủ |

## Hai sản phẩm thật để so

Mở link, tự xem trang giá, rồi mới ghi. Ngày tra ghi dạng dd/mm/yyyy.

| Sản phẩm | Làm việc gì giống bạn | Đơn vị đếm | Giá | Link trang giá | Ngày tra |
|---|---|---|---|---|---|
| Intercom · Fin AI Agent | AI tự trả lời tin nhắn hỗ trợ khách, chuyển người khi cần | Một kết quả (outcome), trong đó resolution là khi "không cần thêm trợ giúp sau câu trả lời cuối của AI" | 0,99 USD mỗi outcome, không tính ghế, có mức cam kết tối thiểu hằng tháng | https://www.intercom.com/pricing | 15/12/2026 |
| Tidio · Lyro AI | Chatbot AI trả lời khách trên website và kênh nhắn tin, chuyển nhân viên | Một cuộc hội thoại tính vào hạn mức của gói tháng (AI và người cùng trừ vào hạn mức) | Gói Starter 33 USD/tháng (50 hội thoại), Growth từ 63 USD/tháng (100 hội thoại) | https://www.tidio.com/pricing/ | 15/12/2026 |

## Decision Note (3 câu)

1. Đơn vị chọn: Usage, đếm một cuộc hội thoại tư vấn hoàn thành (định nghĩa ở Trạm 1), giá 5.800đ mỗi cuộc.
2. Attribution và autonomy, bằng chứng: attribution Cao vì log cho biết cuộc nào trợ lý tự xong, autonomy Trung bình vì 30% còn chuyển người; nên bán theo cuộc xong chứ không bán theo kết quả đăng ký (chưa đo được ai đăng ký nhờ trợ lý) và không bán theo ghế (không có ghế nào).
3. Lệch khỏi gợi ý của ma trận, lý do thị trường: không lệch nhiều, vì Intercom Fin cũng đếm theo kết quả xong. Mình cố ý chọn đếm "cuộc xong" thay vì "cuộc thử", khớp với cách chia chi phí ở Trạm 3, và chủ trung tâm quen trả theo mức dùng (số tin nhắn, số học viên) hơn là trả theo ghế.

## Nếu chọn hybrid

- Phần nền cố định mua được: Không chọn hybrid. Ghi chú: cân nhắc sau khi có dữ liệu thật, nếu khách dùng ít thì thêm phần nền cố định để trả hạ tầng 1.200.000đ mỗi tháng.
