# Trạm 5 · Vì sao họ tin (ô 4)

Cách làm: [docs/07](../docs/07-tram-5-vi-sao-ho-tin.md). Giữ nguyên các tiêu đề và cột đầu của bảng.

## Ba câu người duyệt mua luôn hỏi

Trả lời bằng văn bản, cụ thể cho sản phẩm của bạn.

### 1. AI có bịa không, nói sai với khách thì sao?

Trợ lý AI chỉ được phép trả lời dựa trên bộ tài liệu chuẩn do trung tâm duyệt (bảng học phí, lịch khai giảng, quy chế lớp học) và được kiểm định trên bộ eval trước mỗi lần cập nhật; tỷ lệ tự xử lý đúng (containment) hiện đạt 70% theo eval và chạy thử. Với mọi câu hỏi ngoài bảng giá, yêu cầu giảm học phí, khiếu nại hoặc khi phụ huynh muốn gặp người thật, hệ thống tự động dừng trả lời và chuyển ngay kèm bản tóm tắt sang tư vấn viên của trung tâm (chiếm 30% số cuộc). Toàn bộ log hội thoại được lưu đầy đủ để trung tâm đối chiếu và đội QA nội bộ kiểm tra ngẫu nhiên 5% số cuộc hằng tháng; các cuộc chuyển người hoặc AI trả lời sai gây phản hồi lại trong 24 giờ đều không bị tính phí.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Toàn bộ lịch sử tin nhắn trên Zalo OA, fanpage, số điện thoại phụ huynh, thông tin độ tuổi học viên và bảng học phí nội bộ thuộc hoàn toàn quyền sở hữu của trung tâm tiếng Anh. Hệ thống gọi API mô hình ở chế độ doanh nghiệp có cam kết bằng văn bản không dùng dữ liệu đầu vào/đầu ra để huấn luyện mô hình nền (zero data retention cho training) và không chia sẻ chéo dữ liệu giữa các trung tâm. Dữ liệu chỉ được lưu trong phạm vi phục vụ vận hành, đối chiếu log và QA nội bộ theo đúng phụ lục bảo mật ký với trung tâm.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Toàn bộ lịch sử tin nhắn và thông tin lịch học thử đã được đồng bộ theo thời gian thực về Zalo OA, fanpage và phần mềm EduManager của chính trung tâm nên trung tâm không bị mất dữ liệu vận hành hằng ngày. Trong trường hợp công ty ngừng hoạt động hoặc trung tâm chấm dứt hợp đồng, chúng tôi cam kết bằng văn bản bàn giao toàn bộ bản sao lưu log hội thoại và kịch bản cấu hình ở định dạng chuẩn (CSV/JSON) trong vòng 30 ngày, sau đó xóa vĩnh viễn toàn bộ dữ liệu trên máy chủ và gửi biên bản xác nhận xóa.

## Bộ bằng chứng

Cột "Trạng thái" ghi `Đã có` hoặc `Chưa có`. Đã có: ghi nội dung cụ thể. Chưa có: ghi người làm và deadline (dd/mm/yyyy). Không ô nào trống.

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Đã có | Báo cáo eval chạy thử ghi nhận tỷ lệ containment 70% (2.100/3.000 cuộc tự trả lời xong) và danh sách 30% tình huống bắt buộc chuyển tư vấn viên |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Founder soạn phụ lục hợp đồng miễn trừ, điều khoản không dùng dữ liệu huấn luyện và cơ chế hoàn/không tính phí khi bot sai — deadline 22/12/2026 |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Chưa có | Kỹ sư sản phẩm thiết lập công tắc tắt bot trong 1 phút theo từng trung tâm và luật rollback prompt khi containment tụt dưới 60% — deadline 20/12/2026 |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | File `ngay-28/3-cost-price.xlsx`: chi phí 1.821đ/job hoàn thành, giá bán 5.800đ, biên lãi gộp 68,6% (sau chia EduManager 55,2%), ngưỡng sống còn 54,9% |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Chưa có | Kỹ sư sản phẩm dựng dashboard theo dõi containment hằng ngày, tỷ lệ retry và cảnh báo sớm khi containment dưới 60% — deadline 25/12/2026 |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Đã có | Mẫu báo cáo tháng gửi chủ trung tâm gồm 4 chỉ số: số lịch học thử bot đặt, số tin nhắn ca tối được trả lời ngay, tiền lương ca tối tiết kiệm được và doanh thu khóa học ước tính từ lịch học thử |

## Báo cáo tháng gửi người giữ tiền

Phác thảo 3–4 con số, nói bằng ngôn ngữ của người giữ tiền, không phải độ chính xác mô hình.

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Số lịch học thử đặt qua trợ lý AI | 180 lịch học thử / tháng | Nối thẳng tới mục tiêu tuyển sinh mới; với tỷ lệ chốt 30% và học phí 6 triệu, tương đương 54 học viên mới (~324 triệu doanh thu) |
| Số phụ huynh ca tối & cuối tuần được trả lời ngay | 1.350 phụ huynh (45% tổng tin nhắn, phản hồi dưới 30 giây) | Chứng minh trung tâm không bị mất khách ngoài giờ hành chính khi tư vấn viên nghỉ ca |
| Chi phí nhân sự ca tối tiết kiệm so với cách cũ | 5.820.000 đ / tháng (trả 12,18 triệu thay vì 18 triệu lương 2 tư vấn viên) | Chủ trung tâm nhìn thấy ngay khoản tiết kiệm ròng trên túi ngân sách nhân sự hằng tháng |
| Số ca chuyển tư vấn viên có sẵn tóm tắt | 900 ca khó / tháng (không bị tính phí) | Cho thấy bot biết dừng đúng lúc, giảm tải cho nhân viên mà trung tâm không phải trả tiền cho các ca bot không tự xử lý được |
