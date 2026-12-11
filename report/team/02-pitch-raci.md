# Bài 2 · Pitch kết luận trước và RACI

## Stakeholder chính

- Người / vai trò: **Trưởng phòng Đào tạo** (Champion 1, nhóm quản lý chặt, có quyền duyệt pilot và cử người).
- Mối lo chính: bot trả lời sai về hạn đăng ký học phần hoặc học phí → sinh viên làm sai thủ tục, mất quyền lợi → phòng Đào tạo nhận khiếu nại và chịu trách nhiệm trước nhà trường.

## Pitch của nhóm · tối đa nửa trang

- **Kết luận / đề xuất:** Xin chạy pilot 4 tuần cho một nhóm sinh viên (giả định: sinh viên năm nhất của một ngành), bot chỉ trả lời các chủ đề do phòng duyệt, mỗi câu kèm link văn bản gốc, câu ngoài phạm vi chuyển thẳng chuyên viên.
- **Lý do:** (1) câu hỏi thủ tục lặp lại nhiều vào mùa đăng ký; (2) sinh viên cần trả lời ngoài giờ hành chính; (3) phòng giữ toàn quyền nội dung vì bot chỉ dùng tài liệu phòng duyệt.
- **Bằng chứng:** Chưa có số đo, nên đây là kế hoạch đo. *Trước pilot:* chuyên viên chấm một bộ test khoảng 100 câu hỏi thật (lấy từ email/hotline, đã ẩn danh); pilot chỉ mở khi ≥ 90% câu đúng và có trích dẫn, 0 lỗi nghiêm trọng (sai ngày hoặc sai số tiền). *Trong pilot:* đo tỷ lệ câu được trả lời mà không cần chuyển người, số lượt báo sai, số email hỏi thủ tục của nhóm pilot so với cùng kỳ trước (theo hộp thư của phòng), khảo sát hài lòng cuối pilot.
- **Việc cần quyết định:** Trưởng phòng Đào tạo duyệt phạm vi pilot và cử 1 chuyên viên kiêm nhiệm khoảng 2–3 giờ/tuần, **trước 20/12/2026**, để kịp chấm bộ test trước đợt đăng ký học phần kỳ tới.

**Phản biện có khả năng gặp:** "Nếu bot nói sai hạn đăng ký và sinh viên lỡ hạn thì ai chịu trách nhiệm?"

**Câu trả lời:** Câu nào có ngày hoặc số tiền đều trích nguyên văn và kèm link thông báo chính thức, ghi rõ "căn cứ là văn bản gốc". Ngưỡng 0 lỗi nghiêm trọng phải đạt trên bộ test do chính chuyên viên của phòng chấm thì mới mở pilot. Nếu trong pilot phát hiện một lỗi nghiêm trọng, team tạm dừng bot trong vòng 1 giờ, chuyển toàn bộ sang hotline và báo phòng trong ngày. Toàn bộ hội thoại có log ẩn danh để truy vết. Dùng chính thức vẫn là quyết định riêng của Trưởng phòng sau pilot.

## RACI · 6 dòng

R: thực hiện · A: chịu trách nhiệm cuối · C: tham vấn · I: thông báo. Team dự án gồm **Phan Bá An** (trưởng dự án kiêm kỹ sư AI) và **chuyên viên học vụ kiêm nhiệm** (người phụ trách nội dung, được phòng Đào tạo cử vào team). Stakeholder chỉ là A ở quyết định thuộc quyền của họ và cần họ xác nhận.

| Công việc / quyết định | R | A | C | I |
| --- | --- | --- | --- | --- |
| Chốt danh mục chủ đề và tài liệu nguồn cho pilot | Chuyên viên học vụ, Phan Bá An | Phan Bá An (trưởng dự án) | Trưởng phòng Đào tạo | Cố vấn học tập |
| Xây bộ test và chấm đúng/sai nội dung | Phan Bá An (dựng bộ test), Chuyên viên học vụ (chấm) | Chuyên viên học vụ | Trưởng phòng Đào tạo | Phòng CNTT |
| Theo dõi chỉ số pilot và báo cáo tuần | Phan Bá An | Phan Bá An (trưởng dự án) | Chuyên viên học vụ | Trưởng phòng Đào tạo, Phó hiệu trưởng |
| Cấp quyền SSO và hạ tầng nội bộ (quyết định của CNTT) | Phan Bá An (chuẩn bị hồ sơ kỹ thuật) | Trưởng phòng CNTT | Bộ phận pháp chế | Trưởng phòng Đào tạo |
| **Tạm dừng hệ thống** khi có lỗi nghiêm trọng | Phan Bá An (tắt bot, bật thông báo chuyển hotline), Chuyên viên học vụ (phát hiện, báo lỗi) | Phan Bá An (trưởng dự án) | Phòng CNTT | Trưởng phòng Đào tạo, sinh viên pilot |
| **Xin quyết định dùng chính thức** | Phan Bá An (chuẩn bị hồ sơ kết quả pilot) | Trưởng phòng Đào tạo | Chuyên viên học vụ, Phòng CNTT, Bộ phận pháp chế | Phó hiệu trưởng, sinh viên |

Ghi chú: AI (chatbot) không là A ở dòng nào. Dòng cuối và dòng cấp quyền là quyết định thuộc thẩm quyền stakeholder; cần họ xác nhận phân công. Nếu dùng chính thức cần ngân sách, A chuyển sang Phó hiệu trưởng — sẽ xác minh thẩm quyền ở buổi họp trước 20/12/2026.

Pitch cá nhân 3 câu cho stakeholder khác: [phiếu nháp](../working/02-pitch-ca-nhan.md).
