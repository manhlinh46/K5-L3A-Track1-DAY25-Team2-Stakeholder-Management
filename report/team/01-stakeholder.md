# Bài 1 · Sơ đồ stakeholder và chiến lược

> Nộp 1 ảnh hoặc 1 trang. Cá nhân liệt kê ít nhất 6 stakeholder, sau đó nhóm thống nhất.

**Dự án:** agent soạn nháp phản hồi email và chat cho Khối Chăm sóc khách hàng (CSKH) của một công ty tài chính tiêu dùng · giai đoạn chuẩn bị pilot.

**Bản nộp (1 ảnh):** [01-stakeholder.png](01-stakeholder.png)

![Bài 1 · Sơ đồ bốn nhóm stakeholder và bảng chiến lược](01-stakeholder.png)

Phần dưới là bản text của cùng nội dung trong ảnh, để tiện đọc và tìm kiếm.

## Ma trận ảnh hưởng – quan tâm

Trục dọc: quyền quyết định hoặc khả năng chặn dự án. Trục ngang: mức độ quan tâm của stakeholder đến dự án. (+ được · − mất)

| | Quan tâm thấp | Quan tâm cao |
| --- | --- | --- |
| **Ảnh hưởng cao** | **Giữ hài lòng:** Ban Tổng Giám đốc · *Champion* (+ có ca dùng AI thật để báo cáo HĐQT / − mất ngân sách nếu pilot không ra số); Pháp chế & Tuân thủ · *có thể chặn* (+ chuẩn hoá câu trả lời về lãi, phí / − rủi ro vi phạm quy định bảo vệ người tiêu dùng) | **Quản lý chặt:** Giám đốc Khối CSKH · *Champion* (+ giảm thời gian xử lý, đạt KPI năm / − chịu trách nhiệm khi khách khiếu nại vì trả lời sai); Khối Bảo mật thông tin · *có thể chặn* (+ kiểm soát rủi ro từ đầu / − lộ dữ liệu khách hàng ra API bên ngoài); Trưởng nhóm tổng đài nhóm pilot · *thận trọng* (+ giảm ticket tồn đọng / − KPI nhóm tụt trong tuần đầu chuyển đổi) |
| **Ảnh hưởng thấp** | **Theo dõi:** Khách hàng vay · *trung lập* (+ được trả lời nhanh hơn / − nhận câu trả lời sai hoặc máy móc); Phòng Nhân sự & Đào tạo · *trung lập* (+ có tài liệu đào tạo mới / − phải sửa KPI, mô tả công việc) | **Thông tin đầy đủ:** Tổng đài viên (người dùng) · *lo ngại* (+ bớt gõ lại câu trả lời lặp / − sợ bị thay thế, bị đo năng suất); Phòng CNTT & Dữ liệu · *trung lập* (+ chuẩn hoá API của CRM / − thêm việc, thêm điểm truy cập phải canh); Phòng Sản phẩm · *ủng hộ* (+ biết khách hỏi gì nhiều nhất / − phải cập nhật tài liệu chính sách đúng hạn) |

**Top 2 Champion:** Giám đốc Khối CSKH, Ban Tổng Giám đốc. **Top 2 có thể chặn:** Khối Bảo mật thông tin, Pháp chế & Tuân thủ.

## Đánh giá và chiến lược

| Người / vai trò | Nhóm · thái độ | Được / mất | Mối lo | Hành động tiếp theo | Khi nào |
| --- | --- | --- | --- | --- | --- |
| **Giám đốc Khối CSKH** | Quản lý chặt · **Champion** | + giảm thời gian xử lý, đạt KPI năm / − chịu trách nhiệm khi khách khiếu nại | Agent báo sai lãi, phí; khách khiếu nại, Khối mất điểm với Ban TGĐ | Trình pitch 1 trang (Bài 2), xin 3 quyết định; họp 15 phút mỗi thứ Sáu xem số liệu pilot | Thứ Ba 15/12, sau đó hằng tuần |
| **Ban Tổng Giám đốc** | Giữ hài lòng · **Champion** | + có ca dùng AI thật để báo cáo HĐQT / − mất ngân sách nếu pilot không ra số | Bỏ tiền mà không có kết quả đo được | Không họp riêng. GĐ CSKH đưa 3 con số pilot (thời gian xử lý, % nháp dùng được, số lỗi) vào báo cáo tháng | Cuối tháng 1/2027 |
| **Khối Bảo mật thông tin** | Quản lý chặt · **có thể chặn** | + kiểm soát rủi ro từ đầu / − lộ dữ liệu khách hàng ra API ngoài | Dữ liệu khách hàng (CCCD, số hợp đồng, dư nợ) đi ra API bên ngoài | Gửi hồ sơ kiến trúc: model chạy nội bộ, che dữ liệu trước khi vào model, log 12 tháng; xin lịch thẩm định và bộ tiêu chí trước khi code tiếp | Thứ Hai 14/12 |
| **Pháp chế & Tuân thủ** | Giữ hài lòng · **có thể chặn** | + chuẩn hoá câu trả lời về lãi, phí / − rủi ro vi phạm quy định bảo vệ người tiêu dùng | Câu trả lời về lãi, phí, miễn giảm sai quy định | Mời duyệt danh sách chủ đề agent không được soạn (chuyển người) và 50 câu test về lãi, phí; cam kết số liệu chỉ lấy từ CRM | Tuần 21/12 |
| Trưởng nhóm tổng đài (nhóm pilot) | Quản lý chặt · thận trọng | + giảm ticket tồn đọng / − KPI nhóm tụt tuần đầu | KPI nhóm tụt khi vừa làm vừa học công cụ mới | Đề xuất GĐ giao làm người duyệt chất lượng và không tính KPI năng suất 2 tuần đầu; cùng demo nháp cho 5 tổng đài viên | 15/12 (xin quyết định) · 30/12 (demo) |
| Tổng đài viên (người dùng) | Thông tin đầy đủ · lo ngại | + bớt gõ lại câu trả lời lặp / − sợ bị thay thế, bị đo năng suất | Bị thay thế hoặc bị dùng agent để chấm năng suất cá nhân | Nói rõ agent chỉ soạn nháp, người bấm gửi; không dùng số liệu pilot để chấm năng suất cá nhân; demo trên ticket cũ và ghi phản hồi | 30/12 |

**Người cần để ý thêm:** trưởng nhóm tổng đài và tổng đài viên không chặn được dự án nhưng quyết định bản nháp có được dùng thật hay không. Vì vậy nhóm hai người cần phối hợp với chuyên gia nghiệp vụ của Khối CSKH theo lịch bán thời gian trong pilot (Bài 3); đây là đối tác nội bộ, không phải thành viên thứ ba của nhóm nộp bài.

**Giả định cần xác minh:** thái độ của từng stakeholder là đánh giá của nhóm, chưa phỏng vấn trực tiếp; xác minh qua buổi gặp Bảo mật (14/12) và GĐ CSKH (15/12).
