# Bài 1 · Sơ đồ stakeholder và chiến lược

> Nộp 1 trang. Làm cá nhân: tự liệt kê 8 stakeholder, rồi tự rà lại vị trí theo tiêu chí quyền quyết định / tác động (trục ảnh hưởng) và mức công việc bị ảnh hưởng (trục quan tâm).

**Dự án:** *Trợ lý hỏi đáp học vụ* — chatbot RAG trả lời câu hỏi của sinh viên về quy chế đào tạo, đăng ký học phần, học phí, lịch thi; chỉ trả lời từ văn bản chính thức, mỗi câu kèm trích dẫn, ngoài phạm vi thì chuyển chuyên viên. **Giai đoạn:** đã có prototype, đang xin pilot có kiểm soát. Thái độ ghi dưới đây là **giả định từ quan sát ban đầu**, sẽ xác minh qua buổi gặp ở cột "Khi nào".

## Ma trận ảnh hưởng – quan tâm

| | Quan tâm thấp | Quan tâm cao |
| --- | --- | --- |
| **Ảnh hưởng cao** | **Giữ hài lòng:** Phó hiệu trưởng phụ trách đào tạo (ủng hộ), Phòng CNTT (thận trọng), Bộ phận pháp chế / bảo vệ dữ liệu (thận trọng) | **Quản lý chặt:** Trưởng phòng Đào tạo (ủng hộ có điều kiện), Chuyên viên tư vấn học vụ (thận trọng) |
| **Ảnh hưởng thấp** | **Theo dõi:** Phòng Tài chính – nguồn dữ liệu học phí (trung lập; được: ít câu hỏi lặp / mất: phải cập nhật biểu phí đúng hạn) | **Thông tin đầy đủ:** Sinh viên (ủng hộ), Cố vấn học tập (trung lập; được: bớt câu hỏi thủ tục / mất: lo bot nói khác mình) |

**Cơ sở xếp:** ảnh hưởng cao = có quyền duyệt/dừng, cấp nguồn lực, hoặc có thể chặn kỹ thuật/pháp lý. Phó hiệu trưởng có quyền ngân sách nhưng chỉ theo dõi kết quả nên ở *giữ hài lòng* (chức vụ cao ≠ quản lý chặt). Chuyên viên học vụ không có quyền duyệt nhưng nắm nội dung chuẩn và có thể làm pilot chậm nếu không cập nhật tài liệu, đồng thời khối lượng việc thay đổi trực tiếp → *quản lý chặt*. Sinh viên quan tâm cao nhưng từng người không quyết định dự án → *thông tin đầy đủ*.

## Đánh giá và chiến lược

| Người / vai trò | Nhóm · thái độ | Được / mất | Mối lo | Hành động tiếp theo | Khi nào |
| --- | --- | --- | --- | --- | --- |
| Trưởng phòng Đào tạo | Quản lý chặt · **Champion 1** (ủng hộ có điều kiện) | Giảm câu hỏi lặp mùa đăng ký / chịu trách nhiệm nếu bot trả lời sai quy chế | Sinh viên làm sai thủ tục vì bot, phòng nhận khiếu nại | Trình pitch pilot (Bài 2): phạm vi chủ đề, ngưỡng chất lượng, điều kiện tạm dừng; xin cử 1 chuyên viên kiêm nhiệm | Họp trước 18/12/2026 |
| Phó hiệu trưởng phụ trách đào tạo | Giữ hài lòng · **Champion 2** (ủng hộ chủ trương chuyển đổi số – cần xác minh) | Có kết quả chuyển đổi số đo được / tốn ngân sách nếu mở rộng | Đầu tư nhưng không có hiệu quả rõ | Gửi bản tóm tắt 1 trang sau khi Trưởng phòng duyệt; báo kết quả ở mốc giữa và cuối pilot | Bản tóm tắt tuần 4/12; báo cáo giữa pilot |
| Chuyên viên tư vấn học vụ | Quản lý chặt · **Thận trọng 1** | Bớt trả lời câu lặp / thêm việc rà nội dung, lo bị thay thế | Phải sửa lỗi của bot và gánh trách nhiệm | Mời cùng chọn danh mục chủ đề và chấm bộ test; nói rõ bot chuyển câu khó cho họ, không thay họ | Buổi làm việc 1 giờ trong tuần 16–20/12/2026 |
| Phòng CNTT | Giữ hài lòng · **Thận trọng 2** | Có quy trình triển khai AI rõ / thêm việc vận hành, rủi ro hạ tầng | Hệ thống ngoài chuẩn, lộ tài khoản SSO | Gửi sơ đồ kiến trúc, danh sách quyền cần cấp, phương án chạy trên hạ tầng nội bộ; xin xác nhận bằng văn bản | Trước khi kết nối SSO, trước 27/12/2026 |
| Bộ phận pháp chế / bảo vệ dữ liệu | Giữ hài lòng · thận trọng | Kiểm soát dữ liệu tốt hơn / chịu trách nhiệm nếu lộ dữ liệu sinh viên | Log hội thoại chứa dữ liệu cá nhân | Gửi checklist dữ liệu: không lưu MSSV trong log pilot, ẩn danh câu hỏi dùng để test, thời hạn lưu log | Cùng lúc gửi CNTT |
| Sinh viên (nhóm pilot) | Thông tin đầy đủ · ủng hộ | Có câu trả lời 24/7 kèm nguồn / có thể nhận thông tin sai | Tin bot rồi lỡ hạn | Thông báo rõ "bot hỗ trợ, căn cứ là văn bản chính thức"; nút báo sai trong mỗi câu trả lời; khảo sát cuối pilot | Ngày mở pilot và tuần cuối pilot |
| Cố vấn học tập | Thông tin đầy đủ · trung lập | Bớt câu hỏi thủ tục / lo thông tin lệch | Bot trả lời khác hướng dẫn của mình | Gửi danh mục chủ đề bot trả lời, kênh báo sai | Trước ngày mở pilot |

**Blocker:** hiện chưa xác định người phản đối rõ ràng; CNTT và pháp chế có quyền chặn nên được theo dõi như nhóm thận trọng.
