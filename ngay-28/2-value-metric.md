# Trạm 2 · Đếm cái gì (ô 2)

Cách làm: [docs/04](../docs/04-tram-2-dem-cai-gi.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Chấm hai trục

Theo thực tế hôm nay, không theo kế hoạch.

| Trục | Mức (Thấp / Trung bình / Cao) | Bằng chứng (eval Day 21, log, …) |
|---|---|---|
| Attribution: đo được việc xong là nhờ AI không? | Trung bình | Log Zalo OA/fanpage đo chính xác được cuộc hội thoại nào do AI tự trả lời xong không chuyển người (containment 70% theo eval và chạy thử, tức 2.100/3.000 cuộc) và đếm được 180 lịch học thử đặt qua bot. Tuy nhiên, việc phụ huynh có đóng 6.000.000đ đăng ký khóa hay không còn phụ thuộc giáo viên dạy thử và tư vấn viên gọi chốt, nên chưa chứng minh được 100% doanh thu khóa học là do AI. |
| Autonomy: AI tự làm từ đầu tới cuối, hay cần người? | Cao | Trợ lý AI tự tiếp nhận tin nhắn, trả lời học phí/lịch học và đặt lịch học thử trọn vẹn từ đầu tới cuối cho 70% cuộc hội thoại (2.100 cuộc/tháng) mà không cần tư vấn viên can thiệp; 30% ca khó còn lại có luật tự động chuyển người. |

## Hai sản phẩm thật để so

Mở link, tự xem trang giá, rồi mới ghi. Ngày tra ghi dạng dd/mm/yyyy.

| Sản phẩm | Làm việc gì giống bạn | Đơn vị đếm | Giá | Link trang giá | Ngày tra |
|---|---|---|---|---|---|
| Intercom Fin AI Agent | Trợ lý AI tự trả lời hội thoại hỗ trợ khách hàng và chuyển nhân viên khi gặp ca khó | Outcome (mỗi resolution — hội thoại AI tự giải quyết xong, không tính nếu chuyển người) | 0,99 USD / resolution (~25.740đ), kèm gói nền theo ghế từ 29 USD/ghế/tháng | https://www.intercom.com/pricing | 15/12/2026 |
| Tidio Lyro AI | Chatbot AI trả lời tin nhắn khách hàng tự động trên đa kênh cho doanh nghiệp vừa và nhỏ | Hybrid / Usage (gói tháng kèm hạn mức số cuộc hội thoại Lyro AI xử lý) | Từ 39 USD/tháng (50 cuộc) đến 75–350 USD/tháng cho gói Growth (100–500 cuộc, khoảng 0,70–0,75 USD/cuộc) | https://www.tidio.com/pricing/ | 15/12/2026 |

## Decision Note (3 câu)

1. Đơn vị chọn: **Hybrid (gói nền tháng kèm hạn mức, tính trên đơn vị một cuộc hội thoại tư vấn hoàn thành)** — đếm số cuộc hội thoại trợ lý AI tự trả lời xong không chuyển người (`5.800đ / cuộc hội thoại hoàn thành`, đóng gói chuẩn 2.100 cuộc hoàn thành = `12.180.000đ/tháng`, vượt hạn mức tính thêm `5.800đ/cuộc`).
2. Attribution và autonomy, bằng chứng: Autonomy ở mức **Cao** (AI tự xử lý trọn vẹn 70% = 2.100/3.000 cuộc hội thoại theo eval và chạy thử) và Attribution ở mức **Trung bình** (log hệ thống chứng minh rõ cuộc nào AI tự trả lời xong không cần chuyển tư vấn viên, nhưng không chứng minh được 100% quyết định đóng học phí 6 triệu sau buổi học thử là nhờ AI).
3. Lệch khỏi gợi ý của ma trận, lý do thị trường: Không chọn bán theo outcome "học viên đăng ký khóa" vì attribution chưa đủ cao để tránh tranh cãi hóa đơn ("phụ huynh đăng ký vì bạn giới thiệu hay vì giáo viên dạy thử tốt"), đồng thời đóng gói thành **gói hybrid theo số cuộc hoàn thành** thay vì thu lẻ từng cuộc hoàn toàn vì chủ trung tâm tiếng Anh Việt Nam cần dự trù ngân sách cố định hằng tháng ngang với bảng lương nhân sự, trong khi startup vẫn tránh được rủi ro lỗ khi lượng tin nhắn tăng đột biến mùa tuyển sinh.

## Nếu chọn hybrid

- Phần nền cố định mua được: Gói nền cố định `12.180.000đ/tháng` mua trọn kết nối 1 Zalo OA + 1 fanpage của trung tâm, đồng bộ bảng học phí/lịch học với EduManager, kèm hạn mức **2.100 cuộc hội thoại tư vấn hoàn thành/tháng** (không tính tiền 900 cuộc chuyển tư vấn viên; vượt hạn mức 2.100 cuộc hoàn thành tính thêm `5.800đ/cuộc`, có cảnh báo khi dùng tới 80% và 95% hạn mức).
