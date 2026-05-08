# Document Trail — AI Gym Coach
**Date:** 08/05/2026

## Bảng đối chiếu 5 loại hồ sơ

| # | Loại hồ sơ | Status | Link/Path | Deadline build |
|---|------------|--------|-----------|----------------|
| 1 | Nhật ký kiểm thử claim AI (Tránh vi phạm marketing/Kera) | ✗ | Chưa có | Cuối tuần này (12/05/2026) |
| 2 | Hồ sơ rà soát điều khoản vendor (Anthropic, Supabase, MediaPipe) | ✗ | Chưa có | 15/05/2026 |
| 3 | Nhật ký giám sát giao dịch bất thường (Webhook SePay, Spam API) | ✗ | Chưa có | 20/05/2026 |
| 4 | DPIA / CTIA (Đánh giá tác động chuyển dữ liệu) | ✗ | Chưa có | 30/05/2026 |
| 5 | Phê duyệt nội dung marketing (Founder ký mỗi launch) | ✗ | Chưa có | 12/05/2026 |

## TOP 1 ưu tiên
**Loại:** #1 - Nhật ký kiểm thử claim AI
**Lý do:** AI Gym Coach trực tiếp phân tích tư thế tập tạ nặng, rủi ro chấn thương sức khỏe (Tầng Cao). Nếu các claim marketing về độ chính xác không có evidence đối chứng, founder có rủi ro pháp lý cao nhất theo Điều 198 (giống vụ kẹo Kera "biết rõ là không biết").

## Template build trong 1 tuần
### Người chịu trách nhiệm: CTO / AI Lead
### Tần suất cập nhật: Hàng tuần (Trước buổi Ritual thứ 6) hoặc trước mỗi feature release mới.
### Sample 3-5 dòng:

```markdown
### Nhật ký kiểm thử Model MediaPipe x Claude Haiku
**Ngày test:** [DD/MM/YYYY] | **Người test:** [Tên]
**Tính năng / Claim đang audit:** "Nhận diện lỗi võng lưng bài Deadlift chính xác"

| ID Video | Kết quả AI (Pass/Fail/Lỗi) | Lỗi cụ thể AI báo | Đánh giá của Human PT (Ground Truth) | Sai lệch (Y/N) | Action xử lý |
|----------|----------------------------|-------------------|--------------------------------------|---------------|--------------|
| V-001 | Fail | Lưng cong 30 độ | Đúng, tư thế lưng rất cong | N | Giữ nguyên |
| V-002 | Pass | Hoàn hảo | Lưng hơi cong nhẹ (cần chú ý) | Y | Tuning thêm threshold |
| V-003 | Bị che khuất | Không nhận diện | Lưng thẳng | Y | Bổ sung cảnh báo góc máy tối |

**Kết luận đợt test:** AI nhận diện đúng 8/10 video. Chưa đạt 100% như claim marketing. Tạm thời hạ mức claim xuống "Độ chính xác cao trên 80% (đang đo lường)".
```
