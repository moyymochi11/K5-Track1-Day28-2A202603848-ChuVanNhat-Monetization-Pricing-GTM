# Trạm 1 · Ai trả tiền (ô 1)

Cách làm: [docs/03](../docs/03-tram-1-ai-tra-tien.md). Giữ nguyên các tiêu đề `##`, cột đầu của mỗi bảng và chữ trước dấu `:` để script kiểm được.

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Nền tảng chatbot AI đa kênh hỗ trợ quản lý tin nhắn cho trung tâm tiếng Anh | Phần mềm | Nhân viên marketing / IT / quản lý vận hành | Các phần mềm chat giá rẻ (Pancake, Harasocial 500.000đ – 2.000.000đ/tháng) hoặc ChatGPT 20 USD/tháng |
| Câu B · nhận một phần việc đang có người làm | Tư vấn viên AI trực tin nhắn ca tối (18h–23h) và cuối tuần trên Zalo OA, fanpage, tự trả lời học phí, lịch học và đặt lịch học thử | Nhân sự | Chủ trung tâm / Giám đốc điều hành | Quỹ lương 2 tư vấn viên trực ca tối và cuối tuần (18.000.000đ/tháng) và lượng phụ huynh bị mất vì phản hồi chậm |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Câu B đưa sản phẩm vào **túi ngân sách nhân sự** thay vì chen vào túi phần mềm vốn chật chội (500.000đ–2.000.000đ/tháng). Ở túi nhân sự, người duyệt chi là **chủ trung tâm** — người quyết định nhanh và đang chi sẵn **18.000.000đ/tháng** cho 2 tư vấn viên ca tối, nên sản phẩm được so trực tiếp với lương người trực ca chứ không bị so với công cụ chat rẻ tiền.

## Lần ngược 4 bước

Cho câu đã chọn.

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Trực và trả lời tin nhắn tư vấn tuyển sinh (học phí, lịch khai giảng, kiểm tra trình độ, đặt lịch học thử) trên Zalo OA và fanpage, đặc biệt trong khung 18h–23h và cuối tuần |
| 2. Hôm nay ai làm | 2 tư vấn viên trực ca tối và cuối tuần của trung tâm (hoặc bỏ lỡ tin nhắn khi tư vấn viên quá tải / hết ca) |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | 18.000.000đ/tháng tiền lương cho 2 tư vấn viên (9.000.000đ/người/tháng) để xử lý 3.000 cuộc hội thoại/tháng (45%, tương đương 1.350 cuộc rơi vào 18h–23h và cuối tuần); chưa kể phụ huynh nhắn tối không được trả lời ngay sẽ sang trung tâm khác |
| 4. Ai duyệt khoản đó | Chủ trung tâm tiếng Anh (hoặc Giám đốc điều hành trung tâm) |

## Phạm vi: nói thật

Liệt kê việc người đang làm. Cột 2 ghi đúng một trong hai: `Sản phẩm nhận` hoặc `Vẫn để người`.

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Trả lời ngay 24/7 câu hỏi về học phí, lộ trình, lịch khai giảng, địa chỉ cơ sở trên Zalo OA và fanpage | Sản phẩm nhận | Đọc từ bảng học phí và lịch học chuẩn của trung tâm, xử lý nhiều phụ huynh cùng lúc |
| Gửi link bài kiểm tra trình độ đầu vào và đặt lịch học thử tự động vào khung giờ trống | Sản phẩm nhận | Tự thu thập tên, SĐT, độ tuổi học viên và ghi lịch học thử vào hệ thống quản lý |
| Tư vấn lộ trình học cá nhân hóa cho ca đặc biệt (mất gốc lâu năm, nhu cầu thi gấp, yêu cầu giảm học phí) | Vẫn để người | AI tóm tắt ngữ cảnh hội thoại và chuyển mượt cho tư vấn viên trung tâm |
| Xử lý phụ huynh bức xúc, khiếu nại học phí/giáo viên hoặc yêu cầu gặp nhân viên thật | Vẫn để người | Chuyển ngay cho tư vấn viên, tuyệt đối không để bot tranh luận với phụ huynh |
| Gọi điện nhắc lịch trước giờ học thử và chăm sóc chốt đóng học phí sau buổi học thử | Vẫn để người | Tư vấn viên trung tâm đảm nhận khâu gọi chốt đơn |

## Định nghĩa một job

- Một job là: Một cuộc hội thoại tư vấn trên Zalo OA hoặc fanpage mà trợ lý AI trả lời trọn vẹn câu hỏi (học phí, lịch khai giảng, kiểm tra trình độ hoặc đặt lịch học thử) và sau câu trả lời cuối cùng của AI, phụ huynh không yêu cầu gặp người thật, không bị hệ thống chuyển tư vấn viên và không quay lại hỏi lại cùng vấn đề trong vòng 24 giờ.

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có. Chủ trung tâm trả tiền để một phụ huynh được tư vấn xong trọn vẹn mà tư vấn viên không phải động tay, không phải trả cho từng tin nhắn hay lượt gọi mô hình. |
| Đếm tự động được không? Đếm bằng gì? | Có. Đếm tự động trên log hội thoại Zalo OA/fanpage theo điều kiện: `status = resolved_by_ai`, `escalated_to_human = false`, và không có tin nhắn mở lại cùng chủ đề trong 24 giờ (chiếm 70% = 2.100 cuộc/tháng theo eval). |
| Viết thành câu chặt được không? | Có. Có tiêu chí tính rõ ràng (AI trả lời xong, không chuyển người) và tiêu chí loại trừ rõ ràng (phụ huynh đòi gặp người, AI chuyển tư vấn viên, hoặc bot chỉ chào mà phụ huynh bỏ đi thì không tính job hoàn thành). |
