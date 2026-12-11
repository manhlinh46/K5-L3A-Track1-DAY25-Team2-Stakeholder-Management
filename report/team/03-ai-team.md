# Bài 3 · Thiết kế AI team

> Nộp 1 trang hoặc 1 slide gồm sơ đồ team và bảng thứ tự tuyển.

**Bản nộp (1 trang):** [03-ai-team.png](03-ai-team.png)

![Bài 3 · Sơ đồ AI team và thứ tự tuyển](03-ai-team.png)

- **Giai đoạn dự án:** chuẩn bị pilot, 1 ca dùng (agent soạn nháp cho Khối CSKH); agent đang chạy trên môi trường test, chưa có người dùng thật.
- **Kiến trúc:** **kết hợp**: lõi hai người ở Khối CNTT, phối hợp theo lịch với chuyên gia nghiệp vụ và nhóm pilot tại Khối CSKH. Hai thành viên core kiêm nhiều vai trò: Linh làm project lead và AI/backend; Thắng phụ trách dữ liệu/chất lượng và điều phối pilot. **Lý do:**
  - *Nhu cầu phối hợp:* cần nhận phản hồi tổng đài viên trong ngày. Thắng điều phối demo và thu phản hồi; chuyên gia nghiệp vụ CSKH tham gia bán thời gian, không tính là thành viên thứ ba của nhóm nộp bài.
  - *Lợi ích:* hạ tầng model nội bộ, che dữ liệu, log và bộ test được quản lý tập trung, có thể dùng lại cho ca sau (thu hồi nợ, thẩm định hồ sơ vay).
  - *Hạn chế cần quản lý:* với hai người, không khả thi khi vừa duy trì một kỹ sư nhúng cố định vừa phát triển lõi. Nhóm giữ cả hai người ở lõi, mượn kỹ sư hạ tầng từ CNTT trước pilot và giới hạn công việc đang làm; chuyên gia CSKH hỗ trợ nghiệp vụ theo lịch.
- **Loại team theo Team Topologies:** **Stream-aligned team**. Phù hợp vì team sở hữu trọn một luồng giá trị cho một nhóm người dùng, không phải dịch vụ dùng chung. **Mục tiêu team sở hữu:**
  - *Phạm vi:* luồng “phản hồi khách hàng qua email và chat” từ lúc ticket vào đến lúc gửi.
  - *Đầu ra 8 tuần pilot:* 0 lỗi lãi, phí lọt ra ngoài; ít nhất 60% nháp được gửi nguyên hoặc sửa nhẹ; thời gian xử lý trung bình mỗi ticket giảm 30% so với trước pilot.
  - Khi có ca dùng thứ 2, tách phần hạ tầng model nội bộ thành Platform team nhỏ; chỉ bổ sung kỹ sư triển khai riêng khi mở rộng sang nhiều nhóm tổng đài.

## Sơ đồ và vai trò

```mermaid
flowchart LR
  subgraph CORE["Lõi dự án · Khối CNTT (2 thành viên)"]
    LINH["Linh · Project lead + AI/backend<br/>điều phối, agent, prompt, CRM"]
    THANG["Thắng · Dữ liệu/chất lượng + pilot<br/>chỉ số, kiểm thử, thu phản hồi"]
    MLOPS["Kỹ sư hạ tầng model nội bộ<br/>THIẾU · mượn CNTT, ưu tiên #1"]:::gap
    EVAL["Chuyên gia đánh giá AI độc lập<br/>THIẾU · hỗ trợ/tuyển #3 khi mở rộng"]:::gap
    SEC["Chuyên gia bảo mật AI<br/>hỗ trợ dùng chung với Khối Bảo mật"]:::later
  end
  subgraph CS["Khối CSKH (đối tác pilot)"]
    SME["Chuyên gia nghiệp vụ CSKH<br/>hợp tác 50% thời gian · ưu tiên #2"]:::partner
    USERS["20 tổng đài viên pilot<br/>người dùng, không thuộc team"]:::user
  end
  CORE -- "bản mới, checklist, bộ test" --> CS
  CS -- "phản hồi pilot" --> CORE
  SME --- USERS
  classDef gap stroke:#d81f14,stroke-width:2px,stroke-dasharray:5 3,color:#d81f14
  classDef later stroke:#888,stroke-dasharray:2 2,color:#666
  classDef partner stroke:#946200,stroke-dasharray:4 3,color:#7a5100
  classDef user fill:#f1f3f5,stroke:#bbb
```

Viền liền: hai thành viên hiện có · viền đỏ đứt: năng lực còn thiếu · viền xám chấm: hỗ trợ dùng chung · viền nâu đứt: đối tác nội bộ, không thuộc nhóm hai người.

| Vai trò | Hiện tại: có / thiếu | Sau 6 tháng: cần có / còn thiếu | Trách nhiệm |
| --- | --- | --- | --- |
| Project lead + AI/backend (Linh) | Có · một người kiêm hai vai | Cần duy trì; tách vai nếu quy mô tăng | Điều phối quyết định, xây agent, prompt và kết nối CRM |
| Dữ liệu/chất lượng + điều phối pilot (Thắng) | Có · một người kiêm hai vai | Cần duy trì; bổ sung Data Analyst nếu số liệu tăng | Theo dõi chất lượng, chỉ số pilot, demo và phản hồi người dùng |
| Kỹ sư hạ tầng model nội bộ (MLOps) | **Thiếu** · mượn người CNTT trước pilot | Cần có nếu tiếp tục vận hành | Chạy model nội bộ, che dữ liệu, log theo chính sách |
| Chuyên gia nghiệp vụ CSKH | **Đối tác nội bộ** · hợp tác 50% thời gian, không thuộc nhóm 2 người | Cần duy trì khi pilot/mở rộng | Xây bộ 300 ticket, duyệt tình huống nhạy cảm, cầu nối với tổng đài viên |
| Chuyên gia đánh giá chất lượng AI độc lập | **Thiếu** | Hỗ trợ/thuê ngoài hoặc tuyển khi mở rộng | Rà soát độc lập bộ đánh giá mỗi lần đổi prompt hoặc model |
| Chuyên gia bảo mật AI | Hỗ trợ dùng chung với Khối Bảo mật | Dùng chung; bổ sung riêng nếu rủi ro/quy mô tăng | Rà soát dữ liệu, quyền truy cập và prompt injection |
| Kỹ sư triển khai thứ 2 | Chưa cần ở pilot | Chỉ cần khi mở rộng nhiều nhóm tổng đài | Hỗ trợ triển khai ở các nhóm mới |

## Thứ tự bổ sung 3 vị trí

| Thứ tự | Vị trí | Tự tuyển / thuê ngoài / hợp tác | Vì sao cần lúc này |
| ---: | --- | --- | --- |
| 1 | Kỹ sư hạ tầng chạy model nội bộ (MLOps) | Mượn người của Khối CNTT trước pilot; chỉ tuyển nếu vận hành dài hạn cần headcount | Chưa có hạ tầng nội bộ thì không qua thẩm định và không pilot được. Nhóm hai người không nên gánh thêm vận hành hạ tầng bên cạnh phát triển và đo chất lượng. |
| 2 | Chuyên gia nghiệp vụ CSKH (tổ trưởng kỳ cựu) | Hợp tác/điều chuyển nội bộ 50% thời gian, không tuyển vào nhóm | Giúp xây và chấm bộ 300 ticket, xác định nội dung nhạy cảm và nhận phản hồi tổng đài viên. Cần tham gia trước pilot 11/01. |
| 3 | Chuyên gia đánh giá chất lượng AI độc lập | Thuê ngoài/hỗ trợ dùng chung; tuyển khi mở rộng và có headcount | Trong pilot, Thắng quản lý kiểm thử cùng chuyên gia nghiệp vụ và Linh tự động hóa; cần đánh giá độc lập trước khi mở rộng toàn Khối. |
