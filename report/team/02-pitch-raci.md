# Bài 2 · Pitch kết luận trước và RACI

**Bản nộp (1 ảnh):** [02-pitch-raci.png](02-pitch-raci.png)

![Bài 2 · Pitch và RACI](02-pitch-raci.png)

## Stakeholder chính

- Người / vai trò: **Giám đốc Khối CSKH** (Champion, quản lý chặt, người có quyền quyết định dùng chính thức)
- Mối lo chính:
  1. Agent báo sai lãi, phí, dư nợ; khách khiếu nại lên cơ quan quản lý, Khối CSKH chịu trách nhiệm.
  2. Nhóm pilot vừa làm vừa học công cụ mới, năng suất tụt, ảnh hưởng KPI quý.
  3. Bảo mật hoặc Pháp chế chặn giữa chừng: tốn công mà không ra kết quả.

## Pitch của nhóm · tối đa nửa trang

- **Kết luận / đề xuất:** chạy thử agent soạn nháp phản hồi email và chat cho 1 nhóm 20 tổng đài viên trong 8 tuần, từ 11/01/2027. Agent chỉ soạn nháp; tổng đài viên đọc, sửa, bấm gửi và chịu trách nhiệm như hiện nay.
- **Lý do:** phần lớn ticket là câu hỏi lặp lại (dư nợ, ngày thanh toán, tất toán sớm, đổi thông tin), tổng đài viên đang gõ lại cùng một nội dung. Số dư nợ, lãi, phí được lấy thẳng từ CRM theo từng hợp đồng, model không tự sinh số.
- **Bằng chứng:** chưa có số đo trên ticket thật, nên dùng kế hoạch đo. Trước pilot: chạy trên 300 ticket đã đóng, chuyên gia nghiệp vụ CSKH (tổ trưởng kỳ cựu) chấm. Trong pilot, đo trên ticket thật: thời gian xử lý mỗi ticket trước và sau; tỷ lệ nháp gửi nguyên / sửa nhẹ / viết lại; số lỗi lãi, phí bắt được trước khi gửi; CSAT trước và trong pilot, đối chiếu thêm với nhóm không dùng agent nếu có.
- **Việc cần quyết định (GĐ Khối CSKH):** (1) giao trưởng nhóm pilot làm người duyệt chất lượng; (2) không tính KPI năng suất của nhóm pilot trong 2 tuần đầu; (3) đứng tên đề nghị Khối Bảo mật thẩm định xong trước 08/01/2027.

**Phản biện có khả năng gặp:** “Agent báo sai lãi suất cho khách thì ai chịu trách nhiệm?”

**Câu trả lời:** agent không tự gửi được: nút gửi chỉ có ở tài khoản tổng đài viên. Mọi con số lấy từ CRM và được tô vàng để đối chiếu; chủ đề miễn giảm, tranh chấp, cam kết pháp lý thì agent không soạn mà chuyển thẳng cho người. Pháp chế duyệt 50 câu test về lãi, phí trước ngày chạy; chỉ cần 1 lỗi lãi, phí lọt ra ngoài là tạm dừng hệ thống trong ngày.

## RACI · 6 dòng

Nhóm dự án có hai người: Linh (project lead, AI/backend) và Thắng (dữ liệu/chất lượng, điều phối pilot); mỗi người kiêm nhiều vai. R: thực hiện · A: chịu trách nhiệm cuối · C: tham vấn (hỏi trước) · I: thông báo (báo sau). Mỗi dòng đúng một A, ít nhất một R; AI không là A.

| Công việc / quyết định | R | A | C | I |
| --- | --- | --- | --- | --- |
| Xây agent, prompt và bộ test tự động | Linh | Linh (project lead) | Thắng | GĐ Khối CSKH |
| Duyệt chủ đề cấm và 50 câu test lãi, phí | Thắng | Pháp chế & Tuân thủ | Linh, Trưởng nhóm tổng đài | GĐ Khối CSKH |
| Thẩm định bảo mật, cấp quyền đọc CRM | Linh | Khối Bảo mật thông tin | Thắng | GĐ Khối CSKH |
| Triển khai pilot, đào tạo 20 tổng đài viên | Thắng (điều phối), Linh (kỹ thuật) | Linh (project lead) | Trưởng nhóm tổng đài | GĐ Khối CSKH |
| **Tạm dừng hệ thống** (lỗi lãi, phí lọt ra ngoài; sự cố dữ liệu) | Linh (kỹ sư trực) | Linh (project lead) | Thắng, Bảo mật | GĐ Khối CSKH, Pháp chế |
| **Xin quyết định dùng chính thức** toàn Khối | Linh | GĐ Khối CSKH | Thắng, Trưởng nhóm tổng đài, Bảo mật, Pháp chế | Ban TGĐ (qua báo cáo tháng) |

- Việc nội bộ: Linh và Thắng chia nhau thực hiện; Linh chịu trách nhiệm cuối về phần xây dựng và triển khai. Stakeholder chỉ là A ở quyết định thuộc quyền của họ: Pháp chế (nội dung về lãi, phí), Bảo mật (cấp quyền dữ liệu), GĐ CSKH (dùng chính thức); cần xác nhận trong các buổi làm việc dự kiến.
- Tạm dừng: Linh (kỹ sư trực) tắt agent trong 15 phút; trưởng nhóm tổng đài được quyền yêu cầu dừng; sự cố lộ dữ liệu đi theo quy trình xử lý sự cố của Khối Bảo mật.

Pitch cá nhân 3 câu cho stakeholder khác được làm trong buổi: [phiếu nháp](../working/02-pitch-ca-nhan.md).
