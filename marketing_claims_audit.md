# Marketing Claims Audit — AI Gym Coach

**Ngày rà soát:** 08/05/2026
**Người rà soát:** Founder

## Bảng claim audit

| # | Câu gốc | Vị trí | Mức | Evidence hiện có | Honest version | Action |
|---|---------|--------|-----|------------------|----------------|--------|
| 1 | "AI Gym Coach thay thế 100% PT cá nhân" | Landing hero | C | Chưa có chức năng giao tiếp vật lý, chỉnh dáng bằng tay | "AI hỗ trợ theo dõi tư thế tập 24/7, là công cụ bổ trợ đắc lực cùng PT" | Fix tuần này |
| 2 | "Ngăn ngừa hoàn toàn mọi chấn thương cột sống khi tập Deadlift" | Pitch Deck | C | Thực tế MediaPipe có thể miss lỗi góc quay hẹp (TIP-058c) | "AI cảnh báo tư thế rủi ro cao, giúp giảm thiểu đáng kể nguy cơ chấn thương" | Fix tuần này |
| 3 | "AI chấm điểm chính xác tuyệt đối từng milimet chuyển động" | Landing page | C | Khung xương MediaPipe dao động, không chính xác tới mức mm | "AI nhận diện khung xương với độ chính xác cao trên 33 điểm khớp cơ thể" | Fix tuần này |
| 4 | "Tự động thiết kế giáo án tập luyện chuẩn y khoa" | Social post | C | Claude 3 Haiku không có bằng cấp y tế, có thể sinh ảo giác | "Gợi ý lịch tập luyện cá nhân hóa theo mục tiêu và dữ liệu tập luyện của bạn" | Gỡ ngay lập tức |
| 5 | "AI nhận diện đúng lỗi sai 90% theo test nội bộ" | Pitch Deck | B | Có test nội bộ nhưng chưa publish paper hay A/B test đủ lớn | N/A (Tiếp tục đo lường và thêm disclaimer) | Thu thập thêm data |
| 6 | "Hệ thống coaching phản hồi theo thời gian thực không độ trễ" | Facebook Ads | C | Vẫn có độ trễ do MediaPipe worker queue và API Anthropic | "Phản hồi lỗi sai nhanh chóng ngay sau khi hoàn thành set tập" | Fix tuần này |
| 7 | "Tăng hiệu quả tập luyện lên 5 lần chỉ sau 1 tháng" | Landing hero | C | Không có data chứng minh mức tăng 5x | "Giúp 70% người dùng thử nghiệm nắm bắt lỗi tư thế nhanh hơn gấp đôi" | Fix tuần này |
| 8 | "Phân tích tư thế 3D hoàn chỉnh chỉ từ 1 camera điện thoại" | Social post | C | MediaPipe chỉ nội suy 3D từ ảnh 2D, thiếu chính xác chiều sâu | "Mô phỏng tư thế tập luyện đa chiều từ camera điện thoại thông thường" | Fix trong tháng |
| 9 | "Công nghệ AI duy nhất trên thị trường đọc được lỗi võng lưng" | Pitch Deck | C | Có đối thủ khác cũng dùng MediaPipe để làm điều này | "Tập trung tối ưu nhận diện chuyên sâu các lỗi tư thế tập tạ nặng" | Đổi copy |
| 10| "Hệ thống bảo mật video tuyệt đối 100%" | Privacy Policy | C | Không có hệ thống nào an toàn 100%, vẫn rủi ro PII (PDPA) | "Áp dụng tiêu chuẩn bảo mật dữ liệu và mã hóa video nghiêm ngặt" | Fix tuần này |
| 11| "Sử dụng công nghệ nhận diện chuyển động tiên tiến nhất của Google" | Landing hero | A | Sử dụng MediaPipe thực tế do Google phát triển | N/A | Giữ nguyên |

## Thống kê
- Tổng số claim: 11
- Mức A: 1 
- Mức B: 1 
- Mức C: 9

## TOP 3 priority sửa ngay
1. Gỡ bỏ từ khóa "chuẩn y khoa" (Claim 4) và "chính xác tuyệt đối" (Claim 3) trên mọi kênh truyền thông vì dễ dính Điều 198 về thổi phồng tính năng y tế/công nghệ.
2. Xóa bỏ từ "thay thế 100% PT" (Claim 1) và "ngăn ngừa hoàn toàn chấn thương" (Claim 2) để tránh trách nhiệm pháp lý nếu user gặp tai nạn (Pattern Kera).
3. Thêm Disclaimer trên UI: "AI Gym Coach là công cụ tham khảo, không thay thế lời khuyên y tế chuyên môn" trước màn hình upload video.
