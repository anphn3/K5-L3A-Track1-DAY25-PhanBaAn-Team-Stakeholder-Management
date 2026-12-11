# Bài 3 · Thiết kế AI team

> Nộp 1 trang gồm sơ đồ team và bảng thứ tự tuyển.

- **Giai đoạn dự án:** Thử nghiệm — đã có prototype, chuẩn bị pilot 4 tuần với một nhóm sinh viên; nếu đạt, 6 tháng tới có thể mở rộng sang các phòng khác (Tài chính, Công tác sinh viên).
- **Kiến trúc:** **Nhúng** — **lý do:** *Nhu cầu phối hợp:* việc khó nhất là nội dung đúng quy chế, cần làm việc hằng ngày với phòng Đào tạo, nên người làm AI ngồi cùng quy trình của phòng thay vì ở một đội AI tách riêng. *Lợi ích:* phản hồi nhanh, chuyên viên sửa đáp án chuẩn ngay khi có quy chế mới. *Hạn chế cần quản lý:* chỉ một người làm AI (rủi ro phụ thuộc một người), chưa có chuẩn đánh giá dùng chung cho các phòng khác → giảm bằng runbook, bộ test lưu trong repo, và khi mở rộng sẽ chuyển sang **kết hợp** (nền tảng RAG chung + người AI nhúng ở từng phòng).
- **Loại team theo Team Topologies:** **Stream-aligned** — vì team sở hữu trọn một dòng giá trị cho một nhóm người dùng (sinh viên hỏi học vụ), không cung cấp nền tảng cho team khác. **Mục tiêu team sở hữu:** *Đầu ra:* sinh viên nhận câu trả lời đúng, có nguồn, hoặc được chuyển đúng chuyên viên; kèm bộ test và báo cáo chất lượng tuần. *Phạm vi trách nhiệm:* danh mục chủ đề, pipeline RAG, cơ chế chuyển người, tạm dừng hệ thống. *Không sở hữu:* hạ tầng SSO/máy chủ (CNTT, đóng vai trò platform) và nội dung quy chế (phòng Đào tạo ban hành).

## Sơ đồ và vai trò

```mermaid
flowchart LR
    SV["Sinh viên pilot"] --> Bot["Chatbot RAG"]
    subgraph Team["Team stream-aligned · Trợ lý hỏi đáp học vụ"]
        An["Trưởng dự án + Kỹ sư AI · CÓ (Phan Bá An)"]
        CV["Chuyên viên nội dung học vụ · THIẾU, cần cử ngay"]
        MLOps["Kỹ sư triển khai / MLOps · THIẾU, cần trước dùng chính thức"]
        QA["Kỹ sư AI 2 / QA đánh giá · CẦN trong 6 tháng"]
    end
    An --> Bot
    CV -->|"duyệt tài liệu, chấm bộ test"| An
    MLOps -->|"giám sát, log, tạm dừng"| Bot
    QA -->|"đánh giá hồi quy"| Bot
    Bot -->|"ngoài phạm vi"| CV
    CNTT["Phòng CNTT · platform (SSO, máy chủ)"] -.-> Bot
    PC["Pháp chế / bảo vệ dữ liệu · hợp tác, tham vấn"] -.-> An
```

| Vai trò | Hiện tại: có / thiếu | Sau 6 tháng: cần có / còn thiếu | Trách nhiệm |
| --- | --- | --- | --- |
| Trưởng dự án (PM) | Có — Phan Bá An kiêm | Cần có, tách khỏi kỹ sư AI nếu mở rộng | Phạm vi, làm việc với stakeholder, báo cáo, quyết định tạm dừng |
| Kỹ sư AI / RAG | Có — Phan Bá An kiêm | Cần thêm người thứ hai | Pipeline truy xuất, prompt, trích dẫn, sửa lỗi |
| Chuyên viên nội dung học vụ | **Thiếu** | Cần có (kiêm nhiệm) | Duyệt tài liệu nguồn, đáp án chuẩn, chấm bộ test |
| Kỹ sư triển khai / MLOps | **Thiếu** (An làm tạm thủ công) | Cần có | Triển khai nội bộ, giám sát, log, công tắc tạm dừng |
| QA / đánh giá | Thiếu (An tự chấm) | Cần có | Bộ test hồi quy, theo dõi chất lượng khi đổi model/tài liệu |
| Bảo vệ dữ liệu | Hợp tác, chỉ tham vấn | Cần quy trình định kỳ | Rà log, thời hạn lưu, quyền truy cập |

## Thứ tự bổ sung 3 vị trí

| Thứ tự | Vị trí | Tự tuyển / thuê ngoài / hợp tác | Vì sao cần lúc này |
| ---: | --- | --- | --- |
| 1 | Chuyên viên nội dung học vụ (kiêm nhiệm 2–3 giờ/tuần) | **Hợp tác** — phòng Đào tạo cử người | Không có người chấm đúng/sai thì không có bằng chứng chất lượng, pilot không được mở; đây là trở ngại chặn ngay bây giờ, các vị trí khác chưa có ý nghĩa nếu nội dung chưa đúng. |
| 2 | Kỹ sư triển khai / MLOps (2–3 tháng) | **Thuê ngoài** theo dự án, bàn giao cho CNTT | Cần trước khi xin dùng chính thức: giám sát, log và tạm dừng phải chạy ổn định, không phụ thuộc thao tác tay của một người. Chưa cần trước pilot vì quy mô pilot nhỏ. |
| 3 | Kỹ sư AI 2 / QA đánh giá (part-time hoặc thực tập) | **Tự tuyển** | Cần khi mở rộng sang phòng khác trong 6 tháng: giảm rủi ro phụ thuộc một người và giữ chất lượng khi số tài liệu tăng. Xếp cuối vì chỉ phát sinh sau khi pilot thành công. |
