# Bài 4 · Team Health & Growth Plan

> Nộp kế hoạch 1 trang. Làm cá nhân nên không có điểm của nhiều thành viên. Thay vào đó mình chấm **hai lần** cho mỗi khía cạnh: (a) theo cảm nhận và (b) chỉ theo bằng chứng đang có. Điểm trung bình và khoảng thấp–cao lấy từ hai lần chấm này ([phiếu nháp](../working/04-diem-ca-nhan.md)).

## Hiện trạng

| Khía cạnh | Điểm trung bình | Thấp – cao | Ghi chú / bằng chứng |
| --- | --- | --- | --- |
| Chất lượng AI | 3,0 | 2 – 4 | Thử tay thấy trả lời tốt (cảm nhận 4), nhưng chưa có bộ test nào do chuyên viên chấm, chưa đo tỷ lệ đúng (bằng chứng 2). |
| Tiến độ | 3,0 | 3 – 3 | Prototype xong đúng dự kiến; việc xin pilot và cử chuyên viên chưa bắt đầu. |
| Tinh thần team | 3,5 | 3 – 4 | Động lực tốt, nhưng làm một mình: không có người phản biện, dễ quá tải khi vừa làm PM vừa làm kỹ sư. |
| Tốc độ ra sản phẩm | 2,0 | 2 – 2 | Chưa có môi trường thử với người dùng thật; mỗi lần sửa chỉ tự kiểm trên máy cá nhân. |

**Chỗ điểm lệch nhiều nhất và điều rút ra:** *Chất lượng AI* lệch 2 điểm (4 theo cảm nhận, 2 theo bằng chứng) — lớn nhất trong bảng. Điều rút ra: mình đang tự đánh giá chất lượng bằng vài câu thử, dễ lạc quan; nếu đem cảm nhận này đi pitch thì Trưởng phòng Đào tạo sẽ hỏi ngay "đã kiểm trên câu hỏi thật chưa". Ưu tiên số một là có người ngoài (chuyên viên) chấm trên câu hỏi thật. Tốc độ ra sản phẩm thấp đều ở cả hai lần chấm, nên đó là ưu tiên thứ hai.

## Kế hoạch 30 ngày (11/12/2026 – 10/01/2027)

| 2–3 điều cần cải thiện | Việc thực hiện trong 30 ngày | Người phụ trách | Dấu hiệu hoàn thành |
| --- | --- | --- | --- |
| Có bằng chứng chất lượng AI | Gom khoảng 100 câu hỏi thật đã ẩn danh từ email/hotline; chuyên viên viết đáp án chuẩn và chấm; chạy đánh giá lại mỗi tuần | Phan Bá An (chuyên viên học vụ chấm) | Có bộ test v1 trong repo, báo cáo tỷ lệ đúng + có trích dẫn, danh sách lỗi nghiêm trọng kèm cách sửa |
| Rút ngắn thời gian từ sửa đến người dùng thử | Dựng môi trường thử nội bộ và script chạy bộ test tự động; mời 5 sinh viên thử | Phan Bá An | Có link môi trường thử; xong ít nhất 2 vòng sửa → sinh viên thử → phản hồi, mỗi vòng không quá 2 ngày |
| Giảm làm một mình, nêu vấn đề sớm | Họp 30 phút/tuần với chuyên viên hoặc mentor để rà trở ngại; viết runbook vận hành và quy trình tạm dừng | Phan Bá An | 4 biên bản họp có người và mốc xử lý cho từng trở ngại; runbook được chuyên viên đọc và xác nhận |

- **Một năng lực cần nâng cho một vai trò:** Phan Bá An ở vai trò trưởng dự án — trục **Governance**, hiện **L1 (AI Literate)**, hướng tới **L2 (AI Practitioner)**. Việc học: tự soạn và áp dụng checklist rủi ro cho pilot (dữ liệu cá nhân trong log, thời hạn lưu, quyền truy cập theo quy định hiện hành về bảo vệ dữ liệu cá nhân), quy trình tạm dừng và tiêu chí dừng, rồi nhờ bộ phận pháp chế góp ý một vòng. Mốc L2 là tham khảo, không cam kết đạt trong 30 ngày.
- **Một vị trí cần tuyển hoặc hỗ trợ:** **Chuyên viên nội dung học vụ kiêm nhiệm** (hợp tác với phòng Đào tạo, như vị trí số 1 ở Bài 3). Lý do: điểm lệch lớn nhất nằm ở chất lượng AI, và chỉ người nắm quy chế mới tạo được đáp án chuẩn để đo; thiếu vị trí này thì cả việc cải thiện số 1 lẫn pitch ở Bài 2 đều không có bằng chứng.
