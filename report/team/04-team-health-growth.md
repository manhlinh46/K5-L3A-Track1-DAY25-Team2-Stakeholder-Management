# Bài 4 · Team Health & Growth Plan

> Nộp kế hoạch 1 trang. Mỗi người chấm 1–5; nhóm so điểm và bàn chỗ lệch lớn nhất. Dùng [phiếu nháp](../working/04-diem-ca-nhan.md) nếu cần.

**Bản nộp (1 trang):** [04-team-health-growth.png](04-team-health-growth.png) · Team agent CSKH, 4 người chấm · 11/12/2026

![Bài 4 · Team Health & Growth Plan](04-team-health-growth.png)

## Hiện trạng

Team 4 người đã có agent chạy trên môi trường test. Tinh thần tốt nhưng tiến độ thấp vì hai nghẽn nằm ngoài team: thẩm định bảo mật chưa có lịch và chưa có hạ tầng chạy model nội bộ. Chất lượng mới do kỹ sư tự chấm.

| Khía cạnh | Điểm trung bình | Thấp – cao | Ghi chú / bằng chứng |
| --- | --- | --- | --- |
| Chất lượng AI | 3,3 | 3 – 4 | Mới thử trên 120 ticket cũ, do chính kỹ sư chấm |
| Tiến độ | 2,3 | 2 – 3 | Chưa có lịch thẩm định bảo mật, chưa có hạ tầng model nội bộ |
| Tinh thần team | 3,8 | 3 – 4 | Gắn kết; PM đang kiêm thêm 2 dự án |
| Tốc độ ra sản phẩm | 2,5 | **1 – 4** | Lệch nhất. Kỹ sư thấy nhanh (bản mới lên môi trường test mỗi ngày); PM và data thấy chậm vì chưa tổng đài viên nào dùng |

**Chỗ điểm lệch nhiều nhất và điều nhóm rút ra:** tốc độ ra sản phẩm (1–4). Team đang đo “nhanh” bằng số lần deploy, còn người dùng và sponsor đo bằng việc có gì đến tay tổng đài viên. Thống nhất: tốc độ tính bằng **số tổng đài viên dùng nháp mỗi tuần**.

## Kế hoạch 30 ngày (12/12/2026 – 10/01/2027)

| 2–3 điều cần cải thiện | Việc thực hiện trong 30 ngày | Người phụ trách | Dấu hiệu hoàn thành |
| --- | --- | --- | --- |
| 1. Đo tốc độ bằng người dùng thật, không bằng số lần deploy | Demo nháp cho 5 tổng đài viên trên ticket cũ, ghi phản hồi (30/12); thêm chỉ số “số tổng đài viên dùng nháp/tuần” vào báo cáo tuần | Linh, trưởng nhóm tổng đài | 5 tổng đài viên đã dùng thử, có bảng phản hồi; báo cáo tuần có chỉ số mới |
| 2. Gỡ nghẽn bảo mật trước 11/01 | Gửi hồ sơ kiến trúc, chốt lịch thẩm định với Khối Bảo mật (14/12); trình pitch xin 3 quyết định từ GĐ CSKH (15/12); mượn kỹ sư hạ tầng từ CNTT, mở tin tuyển MLOps (18/12) | Linh, PM | Có lịch thẩm định bằng văn bản; 1 kỹ sư hạ tầng được mượn; tin tuyển đã đăng |
| 3. Chất lượng do người nghiệp vụ chấm, không phải kỹ sư tự chấm | Chuyên gia nghiệp vụ chấm 300 ticket chuẩn; Pháp chế duyệt 50 câu lãi, phí (30/12); bộ đánh giá tự động chạy mỗi lần đổi prompt, báo cáo 1 trang (08/01) | Data analyst, chuyên gia nghiệp vụ, Linh | 300 ticket có nhãn; 50 câu được Pháp chế ký duyệt; bộ đánh giá chạy tự động trong pipeline |

Ngày 08/01: cả team chấm lại Team Health và so với lần này.

- **Một năng lực cần nâng cho một vai trò:** Kỹ sư AI (Linh) · trục **Technical** · năng lực đánh giá chất lượng AI · **L1 (AI Literate) → L2 (AI Practitioner)**: từ chấm tay vài chục mẫu sang bộ đánh giá tự động có nhãn của chuyên gia nghiệp vụ, chạy mỗi lần đổi prompt. Hoạt động phát triển: tự xây bộ đánh giá trên 300 ticket chuẩn, trình báo cáo 1 trang trước 08/01.
- **Một vị trí cần tuyển hoặc hỗ trợ:** kỹ sư hạ tầng chạy model nội bộ (MLOps), mượn 1 người của Khối CNTT trong lúc tuyển (Bài 3, #1). Lý do: đây là nghẽn tiến độ lớn nhất (điểm 2,3). Không có hạ tầng nội bộ thì không qua thẩm định bảo mật và không thể pilot ngày 11/01.
