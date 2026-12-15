# Trạm 3 · Chi phí và giá (ô 2, phần số)

Cách làm: [docs/05](../docs/05-tram-3-chi-phi-va-gia.md). Mọi số chép từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price`. Chạy `py scripts/tom_tat.py` để in số. Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.821 đ | cost, B40 |
| Giá sàn (3 ×) | 5.462 đ / cuộc hoàn thành | price, B23 (mỗi job) hoặc B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 12.600.000 đ / tháng (6.000 đ / cuộc hoàn thành) | price, B29 (một tháng) hoặc B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 5.800 đ / cuộc hoàn thành (12.180.000 đ / tháng cho 2.100 cuộc) | price, B6 |
| Biên lãi gộp | 68,6% | price, B21 |
| Ngưỡng sống còn | 54,9% | price, B34 |
| Eval hiện tại | 70,0% | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,0500 USD | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,0258 USD | cost, B20 |
| Cache tiết kiệm | 48,4% | cost, B21 |
| Tổng chi phí một tháng | 3.823.392 đ | cost, B38 |
| Chi phí mỗi job thử | 1.274 đ | cost, B39 |

## Biến thể HITL

- Chọn: A
- Lý do (một câu): Trung tâm tiếng Anh đã có sẵn tư vấn viên xử lý 900 ca chuyển người/tháng nên khoản 5.400.000đ/tháng đó không nằm trong chi phí của startup; startup chỉ chịu 450.000đ/tháng cho QA nội bộ (đọc lại 5% hội thoại) để kiểm soát chất lượng và giữ biên lãi gộp đạt 68,6%.

## Giá trần: chọn cách nào

- Lý do chọn: Trần theo **nhân công** (50–70% của 18.000.000đ/tháng cho 2 tư vấn viên ca tối) là **9.000.000đ – 12.600.000đ/tháng** (`6.000đ/cuộc hoàn thành`), còn trần theo **giá trị** (10–25% của 324.000.000đ doanh thu học thử đăng ký) là **32.400.000đ – 81.000.000đ/tháng** — chênh nhau hơn 6 lần. Chọn trần theo **Nhân công** vì chủ trung tâm tự kiểm chứng được ngay trên bảng lương 18 triệu/tháng họ đang chi, còn doanh thu khóa học phụ thuộc thêm vào giáo viên dạy thử và sale chốt đơn nên khách sẽ không chấp nhận neo giá theo doanh thu khóa học.

## Ngưỡng sống còn

- Một câu: Ngưỡng sống còn của tỷ lệ containment để giữ biên lãi gộp 60% ở giá bán 5.800đ/cuộc là **54,9%**, thấp hơn eval hiện tại **70,0%** một khoảng đệm an toàn **15,1 điểm phần trăm**; nếu containment thực tế rơi xuống dưới 55%, ưu tiên tối ưu prompt và bổ sung FAQ học phí/lịch học để kéo containment trở lại trên 65% thay vì gánh thêm biến thể HITL B.
