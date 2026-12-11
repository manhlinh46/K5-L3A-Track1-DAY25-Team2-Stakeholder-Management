# Bài 4 · Team Health & Growth Plan

> Nộp kế hoạch 1 trang. Mỗi người chấm 1–5; nhóm so điểm và bàn chỗ lệch lớn nhất. Dùng [phiếu nháp](../working/04-diem-ca-nhan.md) nếu cần.

**Bản nộp (1 trang):** [04-team-health-growth.png](04-team-health-growth.png) · Team agent CSKH, 2 thành viên nhóm chấm · 11/12/2026

![Bài 4 · Team Health & Growth Plan](04-team-health-growth.png)

## Hiện trạng

Nhóm dự án hiện có hai thành viên: Linh kiêm project lead và AI/backend; Thắng phụ trách dữ liệu/chất lượng và điều phối pilot. Một chuyên gia nghiệp vụ CSKH sẽ hỗ trợ bán thời gian, không tính là thành viên thứ ba; MLOps và đánh giá độc lập còn thiếu. Agent đang chạy trên môi trường test. Tiến độ bị nghẽn bởi lịch thẩm định bảo mật chưa có và hạ tầng chạy model nội bộ chưa sẵn sàng; chất lượng mới do kỹ sư tự chấm.

| Khía cạnh | Điểm trung bình | Thấp – cao | Ghi chú / bằng chứng |
| --- | --- | --- | --- |
| Chất lượng AI | 3,0 | 3 – 3 | Mới thử trên 120 ticket cũ, do chính kỹ sư chấm |
| Tiến độ | 2,5 | 2 – 3 | Chưa có lịch thẩm định bảo mật, chưa có hạ tầng model nội bộ |
| Tinh thần team | 4,0 | 4 – 4 | Cả hai thành viên chấm 4; cần giữ nhịp phối hợp khi mỗi người kiêm nhiều vai |
| Tốc độ ra sản phẩm | 3,5 | 3 – 4 | Linh chấm 4, Thắng chấm 3; bản mới lên môi trường test nhưng chưa có tổng đài viên dùng thử |

**Chỗ điểm lệch lớn nhất và điều nhóm rút ra:** tiến độ và tốc độ ra sản phẩm cùng lệch 1 điểm. Nhóm chọn tốc độ làm ưu tiên vì chưa có tổng đài viên dùng thử; tốc độ cần được đo bằng **số tổng đài viên dùng nháp mỗi tuần**, không chỉ bằng số lần deploy.

## Kế hoạch 30 ngày (12/12/2026 – 10/01/2027)

| 2–3 điều cần cải thiện | Việc thực hiện trong 30 ngày | Người phụ trách | Dấu hiệu hoàn thành |
| --- | --- | --- | --- |
| 1. Đo tốc độ bằng người dùng thật, không bằng số lần deploy | Demo nháp cho 5 tổng đài viên trên ticket cũ, ghi phản hồi (30/12); thêm chỉ số “số tổng đài viên dùng nháp/tuần” vào báo cáo tuần | Thắng điều phối; Linh hỗ trợ kỹ thuật; trưởng nhóm tổng đài | 5 tổng đài viên đã dùng thử, có bảng phản hồi; báo cáo tuần có chỉ số mới |
| 2. Gỡ nghẽn bảo mật trước 11/01 | Gửi hồ sơ kiến trúc và chốt lịch thẩm định với Khối Bảo mật (14/12); Linh trình pitch xin 3 quyết định từ GĐ CSKH (15/12); mượn kỹ sư hạ tầng từ CNTT trước pilot | Linh; Thắng theo dõi đầu việc | Có lịch thẩm định bằng văn bản; kỹ sư hạ tầng CNTT được phân công hỗ trợ |
| 3. Chất lượng do người nghiệp vụ chấm, không phải kỹ sư tự chấm | Thắng phối hợp chuyên gia nghiệp vụ gắn nhãn 300 ticket; Pháp chế duyệt 50 câu lãi, phí (30/12); Linh tích hợp bộ đánh giá tự động mỗi lần đổi prompt và làm báo cáo (08/01) | Thắng, chuyên gia nghiệp vụ, Linh | 300 ticket có nhãn; 50 câu được Pháp chế duyệt; bộ đánh giá chạy trong pipeline |

Ngày 08/01: cả team chấm lại Team Health và so với lần này.

- **Một năng lực cần nâng cho một vai trò:** Kỹ sư AI (Linh) · trục **Technical** · đánh giá chất lượng AI · **L1 (AI Literate) → L2 (AI Practitioner)**: từ rà soát thủ công sang bộ đánh giá tự động có nhãn của chuyên gia nghiệp vụ. Linh tích hợp bộ đánh giá trên 300 ticket chuẩn vào pipeline và trình báo cáo trước 08/01; Thắng phối hợp quản lý dữ liệu và kết quả kiểm thử.
- **Một vị trí cần tuyển hoặc hỗ trợ:** kỹ sư hạ tầng chạy model nội bộ (MLOps), ưu tiên mượn người của Khối CNTT trước pilot; chỉ tuyển riêng nếu nhu cầu vận hành dài hạn được xác nhận (Bài 3, #1). Lý do: đây là nghẽn tiến độ lớn nhất (điểm 2,5). Không có hạ tầng nội bộ thì không qua thẩm định bảo mật và không thể pilot ngày 11/01.
