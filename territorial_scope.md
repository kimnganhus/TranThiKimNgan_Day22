# Territorial Scope — AI Gym Coach
**Date:** 08/05/2026

## Câu hỏi 1: User EU?
- Có user EU hiện tại: ~5 users (Khách du lịch EU tải app tại Việt Nam)
- Kế hoạch mở rộng EU 12 tháng: NO (Chỉ tập trung thị trường nội địa VN)
- **Kết luận:** GDPR & EU AI Act áp dụng = **YES** (Chỉ giới hạn với nhóm khách hàng là công dân EU này. Tuy số lượng ít, vẫn phải đảm bảo tính năng Delete Account ẩn danh dữ liệu triệt để).

## Câu hỏi 2: Dữ liệu Việt Nam?
### Loại dữ liệu cá nhân đang xử lý:
1. Thông tin định danh cơ bản: Họ tên, Email, Số điện thoại (Supabase Auth).
2. Dữ liệu sinh trắc học/hình ảnh: Video quay toàn thân rõ mặt trong quá trình tập luyện.
3. Dữ liệu sức khỏe cơ bản: Chiều cao, cân nặng, tiền sử chấn thương (nếu user khai báo để AI cá nhân hóa).
4. Dữ liệu tài chính: Lịch sử giao dịch, số tài khoản ngân hàng (thông qua webhook SePay).
5. Hành vi: Nhật ký tập luyện, tần suất dùng app.

### Có chuyển ra nước ngoài: 
- **YES.** AI Gym Coach gọi API Claude 3 Haiku của Anthropic (US) để phân tích lỗi tư thế dựa trên metadata JSON. Database Supabase và Worker Railway cũng được host tại các region như Singapore/US.

### Kết luận: 
- PDPL áp dụng = **YES** (Bắt buộc).
- Cần làm CTIA (Đánh giá tác động chuyển dữ liệu ra nước ngoài) = **YES**.

## Câu hỏi 3: Tầng rủi ro Luật AI VN?
- **Phân loại:** **Tầng Cao** (High-risk).
- **Lập luận:** Mặc dù không phải bệnh viện, nhưng ứng dụng đưa ra các chỉ dẫn và phân tích tư thế tạ nặng (Deadlift, Squat). Việc AI nhận diện sai góc (False Positive) có khả năng trực tiếp dẫn đến việc người dùng tập sai và gặp chấn thương cột sống/xương khớp (Tác động trực tiếp tới sức khỏe và an toàn của con người).
- **Nghĩa vụ tương ứng:** 
  - Đánh giá sự phù hợp của AI trước khi ra mắt tính năng mới.
  - Thông báo và đăng ký trên Cổng AI Quốc gia (Bộ KH&CN).
  - Phải có sự giám sát của con người (Disclaimer mạnh, hoặc tùy chọn cho phép PT thật review lại kết quả AI).
  - Báo cáo lập tức nếu xảy ra sự cố chấn thương do AI khuyên sai.
  - Lưu log đầy đủ chu kỳ AI hoạt động để truy vết.

## 4 deadlines đã note vào Notion
- [x] 1/1/2026 — PDPL hiệu lực (đã qua)
- [x] 1/3/2026 — Luật AI VN hiệu lực (đã qua)
- [ ] 2/8/2026 — EU AI Act high-risk (3 tháng nữa)
- [ ] 1/3/2027 — Hết ân hạn cho startup (10 tháng nữa - Cần xây dựng xong DPO và Audit AI)
