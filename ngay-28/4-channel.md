# Trạm 4 · Gặp khách ở đâu (ô 3)

Cách làm: [docs/06](../docs/06-tram-4-gap-khach-o-dau.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Pain moment

Đủ 3 phần.

| Phần | Của bạn |
|---|---|
| Mấy giờ | 20h30 – 22h30 các buổi tối trong tuần và ngày cuối tuần (chiếm 45% tổng tin nhắn, tức ~1.350 cuộc/tháng) |
| Khách đang làm gì | Phụ huynh vừa tan làm, kèm con học xong nên nhắn tin hỏi học phí, lịch khai giảng và xin đặt lịch học thử; trong khi đó tư vấn viên ca tối quá tải hoặc đã hết ca, còn sáng hôm sau quản lý trung tâm kiểm tra thấy tin nhắn bị bỏ lỡ và khách đã sang trung tâm khác |
| Đang nhìn vào app, kênh nào | Phụ huynh đang mở Zalo OA hoặc Facebook Messenger (fanpage của trung tâm); quản lý trung tâm đang mở phần mềm quản lý EduManager và hộp thư Zalo OA / fanpage |

## Điểm nhúng

- Sản phẩm nằm ở: Trực tiếp trong **Zalo OA và fanpage Facebook hiện có của trung tâm**, đồng bộ dữ liệu lịch học thử và thông tin phụ huynh thẳng vào phần mềm quản lý **EduManager** đang dùng hằng ngày — không bắt phụ huynh hay tư vấn viên mở thêm tab mới hay cài app mới.

## Tiền nuôi kênh

Chép từ tab `channel`. Giữ nguyên chữ ở cột "Con số".

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Doanh thu một khách mỗi tháng | 12.180.000 đ | channel, B13 |
| Doanh thu một khách mỗi tháng (USD) | 468,5 USD | channel, B14 |
| Ngân sách CAC | 100.279.296 đ | channel, B16 |
| Chi phí thật để có một khách bằng người đi bán | 25.000.000 đ | channel, B6 |
| Ngân sách CAC ÷ chi phí thật (lần) | 4,0 lần | channel, B17 |
| Biên lãi gộp nếu chia doanh thu cho đối tác | 55,2% | channel, B18 |

- Kết luận vùng chết: Doanh thu một khách **468,5 USD/tháng** nằm gọn trong **vùng chết kinh nghiệm (50–1.000 USD/tháng)**: quá đắt để chủ trung tâm tự mua PLG mà không có người tư vấn, còn nếu đi Sales-led thuần thì dù ngân sách CAC 12 tháng (`100.279.296đ`) gấp `4,0 lần` chi phí chốt 1 khách (`25.000.000đ`), startup vẫn phải ứng trước 25 triệu tiền mặt và nuôi đội sales đi gõ cửa từng trung tâm rất chậm; lối thoát tối ưu là **đi qua đối tác phần mềm (Partner-led)** để né bài toán chi phí tìm khách.

## Kênh 90 ngày

Đúng 1 kênh.

- Kênh: Partner-led
- Lý do bằng số: Doanh thu `12.180.000đ/tháng` (`468,5 USD/tháng`) rơi vào vùng chết, nên PLG khó chốt còn Sales-led tốn `25.000.000đ/khách` tiền mặt và mở rộng chậm. Đi qua đối tác **EduManager** (1.200 trung tâm đang dùng) giúp tiếp cận đúng điểm nhúng nơi quản lý trung tâm làm việc hằng ngày mà không tốn `25.000.000đ` CAC ứng trước; sau khi chia `30%` doanh thu cho đối tác, biên lãi gộp vẫn đạt **55,2%** (vượt ngưỡng an toàn 50%).
- Tên công ty đối tác: EduManager (phần mềm quản lý trung tâm tiếng Anh, tên giả theo đề bài A, đang phục vụ 1.200 trung tâm)
- Đối tác được gì ngoài hoa hồng: Phần mềm EduManager có thêm tính năng "tự động chốt lịch học thử 24/7 từ Zalo OA/fanpage đổ thẳng vào CRM", giúp tăng tỷ lệ giữ chân (retention) khách hàng trung tâm và tạo lợi thế cạnh tranh trước các phần mềm quản lý khác mà không phải tự xây đội ngũ AI.
- Nếu họ bỏ mình ngày mai, họ mất gì: Mất nguồn doanh thu chia sẻ định kỳ `3.654.000đ/trung tâm/tháng` (`30% × 12.180.000đ`), mất tính năng tự động hóa tuyển sinh ca tối khiến các trung tâm đang bật bot có nguy cơ chuyển sang đối thủ có tích hợp AI.

## Kế hoạch 90 ngày

Ba chặng. Mỗi chặng có số và có người chịu trách nhiệm. Tháng 1 là học, chưa phải scale.

| Chặng | Mục tiêu bằng số | Người chịu trách nhiệm | Làm gì, thu dữ liệu hay chỉ số gì |
|---|---|---|---|
| Tháng 1 · học sâu với ít khách, làm tận tay | 5 trung tâm tiếng Anh chạy thử tận tay (cài đặt trực tiếp để lấy dữ liệu thật và 3 case study) | Founder & kỹ sư sản phẩm | Cài tận tay lên Zalo OA/fanpage, đo containment thực tế (mục tiêu ≥ 70%), tỷ lệ đặt lịch học thử, thời gian QA và hoàn thiện tích hợp API với EduManager |
| Tháng 2–3 · nhân rộng qua kênh đã chọn | 20 trung tâm bật bot hoạt động thật qua kênh phân phối EduManager (trong tệp 1.200 trung tâm) | Co-founder phụ trách đối tác (BD) & đội CSKH | Triển khai nút "Bật trợ lý tư vấn ca tối" ngay trong EduManager kèm dùng thử 7 ngày; theo dõi đèn báo sớm Day 27: tỷ lệ trung tâm thật sự bật bot trên tổng số được giới thiệu, containment ≥ 65%, và biên sau chia ≥ 55% |
| Tháng 4 trở đi · chỉ mở rộng sau khi thắng rõ một ngách | Đạt 50 trung tâm trả phí ổn định (tỷ lệ gia hạn tháng 3 ≥ 85%) rồi mới mở sang trung tâm luyện thi / năng khiếu | Founder & BD | Điều kiện mở rộng: hoàn tất thắng rõ ngách trung tâm tiếng Anh (containment ổn định ≥ 70%, churn < 5%/tháng, quy trình onboarding qua EduManager dưới 48 giờ) trước khi nhân bản sang đối tác phần mềm ngành giáo dục khác |
