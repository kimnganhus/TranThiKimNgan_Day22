# AI Compliance Audit v2 — AI Gym Coach
**Date:** 08/05/2026
**Auditor:** AI Compliance Officer

Dựa trên PRD, tech stack (MediaPipe, Supabase, Claude Haiku, SePay) và các tài liệu nội bộ, phát hiện 7 vi phạm pháp lý tiềm ẩn sau:

---

### VI PHẠM 1: Marketing thổi phồng tính năng thay thế con người
- **Luật áp dụng:** Bộ luật Hình sự Việt Nam
- **Điều:** Điều 198 (Lừa dối khách hàng)
- **Bằng chứng trong sản phẩm:** Trích nguyên văn từ Landing hero: *"AI Gym Coach thay thế 100% PT cá nhân"* nhưng hệ thống không có khả năng tương tác vật lý.
- **Pattern khớp với:** Vụ kẹo Kera (Marketing thổi phồng claim không có evidence, "biết rõ là không biết").
- **Hành động sửa:** 
  1. Xóa ngay lập tức cụm từ "thay thế 100%".
  2. Sửa thành "Công cụ AI bổ trợ theo dõi tư thế 24/7".
  3. Thêm disclaimer yêu cầu có PT đối với người mới bắt đầu.
- **Deadline:** Khắc phục ngay trong tuần này.

### VI PHẠM 2: Khẳng định độ chính xác vô căn cứ
- **Luật áp dụng:** Bộ luật Hình sự Việt Nam
- **Điều:** Điều 198 (Lừa dối khách hàng)
- **Bằng chứng trong sản phẩm:** Trích nguyên văn từ Pitch Deck: *"AI chấm điểm chính xác tuyệt đối từng milimet chuyển động"* trong khi MediaPipe có sai số do nội suy 2D sang 3D.
- **Pattern khớp với:** Vụ kẹo Kera (Marketing thổi phồng claim không có evidence, quảng cáo tính năng vượt quá thực tế kiểm nghiệm).
- **Hành động sửa:**
  1. Gỡ bỏ từ "chính xác tuyệt đối" trên mọi tài liệu.
  2. Thay bằng "Độ chính xác cao trên 33 điểm khớp".
  3. Bắt đầu build Nhật ký kiểm thử claim AI (Document Trail #1) để đo đạc data thực tế.
- **Deadline:** Khắc phục ngay trong tuần này.

### VI PHẠM 3: Khẳng định tính chuẩn y khoa khi dùng AI tạo sinh
- **Luật áp dụng:** Bộ luật Hình sự Việt Nam
- **Điều:** Điều 198 (Lừa dối khách hàng)
- **Bằng chứng trong sản phẩm:** Trích nguyên văn từ Social post: *"Tự động thiết kế giáo án tập luyện chuẩn y khoa"*, trong khi dùng Claude 3 Haiku API (có rủi ro hallucination).
- **Pattern khớp với:** Vụ kẹo Kera (Marketing thổi phồng claim không có evidence, khẳng định tính y tế mà không có kiểm định chuyên môn).
- **Hành động sửa:**
  1. Chặn LLM sinh lời khuyên y tế bằng System Prompt ("TUYỆT ĐỐI không khuyên chữa bệnh hay thiết kế giáo án trị liệu").
  2. Gỡ bỏ cụm "chuẩn y khoa" trên các kênh.
  3. Giới hạn tính năng chỉ ở mức "Gợi ý lịch tập dựa trên cường độ".
- **Deadline:** Khắc phục ngay trong tuần này.

### VI PHẠM 4: Rủi ro rò rỉ hình ảnh/video cá nhân
- **Luật áp dụng:** Luật Bảo vệ dữ liệu cá nhân (PDPL)
- **Điều:** Điều 30 (Kiểm soát bảo mật từ thiết kế) & Điều 8
- **Bằng chứng trong sản phẩm:** Trích nguyên văn từ Rules nội bộ: *"Kỹ sư backend truy cập vào Supabase Storage (bucket videos-raw)... hoặc upload lên các công cụ public (như ChatGPT/Claude) để debug lỗi"*.
- **Pattern khớp với:** Vụ rò rỉ CIC (Xử lý dữ liệu cá nhân thiếu kiểm soát bảo mật, dữ liệu khách hàng bị rò rỉ do vận hành lỏng lẻo).
- **Hành động sửa:**
  1. Cấu hình RLS Policy trên Supabase chặn hoàn toàn quyền tải file raw từ UI Admin.
  2. Xóa raw video tự động qua cronjob sau 24h.
  3. Cấp tài khoản Claude for Work/Enterprise cho team dev để phân tích log an toàn.
- **Deadline:** 1/1/2026 (Đã quá hạn - Cần làm ngay).

### VI PHẠM 5: Chuyển dữ liệu ra nước ngoài không đánh giá tác động
- **Luật áp dụng:** Luật Bảo vệ dữ liệu cá nhân (PDPL)
- **Điều:** Điều 30 (Yêu cầu đánh giá tác động DPIA trong 60 ngày)
- **Bằng chứng trong sản phẩm:** Trích nguyên văn Data Flow / PRD: Gửi *"JSON data sang Anthropic API (Mỹ)"* để phân tích nhưng chưa có hồ sơ CTIA.
- **Pattern khớp với:** Vụ rò rỉ CIC (Xử lý dữ liệu cá nhân thiếu kiểm soát bảo mật khi chuyển data khách hàng ra máy chủ nước ngoài).
- **Hành động sửa:**
  1. Khảo sát lại luồng dữ liệu truyền qua API Anthropic xem có PII không (nếu có, phải ẩn danh trước khi gửi).
  2. Điền form DPIA/CTIA theo mẫu của Bộ Công an.
  3. Nộp hồ sơ đánh giá lên cổng thông tin quốc gia.
- **Deadline:** Xong trước 30/05/2026.

### VI PHẠM 6: Chưa thực hiện nghĩa vụ AI Tầng Cao
- **Luật áp dụng:** Luật AI Việt Nam 134/2025/QH15
- **Điều:** Điều 9 (Phân loại tầng rủi ro)
- **Bằng chứng trong sản phẩm:** Trích nguyên văn Risk Register: *"AI Gym Coach trực tiếp phân tích tư thế tập tạ nặng, rủi ro chấn thương sức khỏe (Tầng Cao)"* nhưng chưa phân loại và đăng ký chính thức với cơ quan chức năng.
- **Pattern khớp với:** Vụ kẹo Kera (Founder có tâm lý "biết rõ là không biết", đưa giải pháp tác động tới sức khỏe ra thị trường mà chưa tuân thủ kiểm định pháp lý).
- **Hành động sửa:**
  1. Tự phân loại sản phẩm là "Tầng Cao" (ảnh hưởng sức khỏe).
  2. Bổ sung nhãn dán bắt buộc trên giao diện UI: "Đây là hệ thống AI phân tích, cần có người giám sát".
  3. Chuẩn bị hồ sơ đăng ký CSDL AI Quốc gia.
- **Deadline:** Ân hạn đến 1/3/2027 (Nhưng phải làm hồ sơ từ bây giờ).

### VI PHẠM 7: Dung túng giao dịch bất thường (Webhook SePay)
- **Luật áp dụng:** Bộ luật Hình sự Việt Nam
- **Điều:** Điều 324 (Rửa tiền)
- **Bằng chứng trong sản phẩm:** Trích nguyên văn Risk Register: *"Tài khoản Pro mua bằng thẻ tín dụng ảo/chùa qua cổng SePay"* nhưng không có cơ chế chặn dòng tiền bẩn.
- **Pattern khớp với:** Vụ Mr Pips / Shark Bình (Cung cấp hạ tầng cho khách hàng có dấu hiệu phạm tội, dung túng giao dịch bất thường vì lợi nhuận).
- **Hành động sửa:**
  1. Setup Alert nếu 1 IP thực hiện quá 5 giao dịch thanh toán mua Pro/giờ.
  2. Ghi chép Nhật ký giám sát giao dịch bất thường (Document Trail #3) hàng tuần.
  3. Lập cơ chế tự động Block account có IP nước ngoài khả nghi thanh toán lượng lớn liên tục và báo cáo.
- **Deadline:** Khắc phục ngay lập tức (Code logic block trong tuần sau).
