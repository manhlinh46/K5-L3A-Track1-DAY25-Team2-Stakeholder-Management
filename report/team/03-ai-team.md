# Bài 3 · Thiết kế AI team

> Nộp 1 trang hoặc 1 slide gồm sơ đồ team và bảng thứ tự tuyển.

**Bản nộp (1 trang):** [03-ai-team.png](03-ai-team.png)

![Bài 3 · Sơ đồ AI team và thứ tự tuyển](03-ai-team.png)

- **Giai đoạn dự án:** chuẩn bị pilot, 1 ca dùng (agent soạn nháp cho Khối CSKH); agent đang chạy trên môi trường test, chưa có người dùng thật.
- **Kiến trúc:** **kết hợp**: lõi tập trung ở Khối CNTT, một kỹ sư nhúng tại Khối CSKH. **Lý do:**
  - *Nhu cầu phối hợp:* pilot cần người ngồi cạnh tổng đài viên để sửa nháp theo phản hồi trong ngày. Team đang ngồi tập trung ở CNTT nên xa người dùng (Bài 4: lệch nhất ở tốc độ ra sản phẩm).
  - *Lợi ích:* hạ tầng model nội bộ, che dữ liệu, log và bộ test chỉ làm một lần ở lõi, dùng lại cho ca sau (thu hồi nợ, thẩm định hồ sơ vay).
  - *Hạn chế cần quản lý:* team 4 người, nếu nhúng hết thì không ai giữ phần nền; người nhúng (3 ngày/tuần) dễ bị kéo khỏi lõi. Nhóm chỉ nhúng 1 người và tuyển chuyên gia nghiệp vụ từ chính Khối CSKH.
- **Loại team theo Team Topologies:** **Stream-aligned team**. Phù hợp vì team sở hữu trọn một luồng giá trị cho một nhóm người dùng, không phải dịch vụ dùng chung. **Mục tiêu team sở hữu:**
  - *Phạm vi:* luồng “phản hồi khách hàng qua email và chat” từ lúc ticket vào đến lúc gửi.
  - *Đầu ra 8 tuần pilot:* 0 lỗi lãi, phí lọt ra ngoài; ít nhất 60% nháp được gửi nguyên hoặc sửa nhẹ; thời gian xử lý trung bình mỗi ticket giảm 30% so với trước pilot.
  - Khi có ca dùng thứ 2, tách phần hạ tầng model nội bộ thành Platform team nhỏ.

## Sơ đồ và vai trò

```mermaid
flowchart LR
  subgraph CORE["Lõi AI · Khối CNTT (tập trung)"]
    PM["PM<br/>mục tiêu, stakeholder, số liệu pilot"]
    ENG["Kỹ sư AI / backend<br/>agent, prompt, kết nối CRM"]
    DA["Data analyst<br/>dữ liệu ticket, đo thời gian xử lý"]
    MLOPS["Kỹ sư hạ tầng model nội bộ<br/>THIẾU · tuyển #1"]:::gap
    EVAL["Kỹ sư đánh giá chất lượng AI<br/>THIẾU · tuyển #3"]:::gap
    SEC["Kỹ sư bảo mật AI<br/>6 tháng tới · dùng chung với Khối Bảo mật"]:::later
  end
  subgraph CS["Khối CSKH (nhúng)"]
    EMB["Kỹ sư AI (Linh)<br/>nhúng 3 ngày/tuần"]
    SME["Chuyên gia nghiệp vụ CSKH<br/>THIẾU · tuyển #2"]:::gap
    FDE2["Kỹ sư triển khai thứ 2<br/>6 tháng tới · khi mở rộng toàn Khối"]:::later
    USERS["20 tổng đài viên pilot<br/>người dùng, không thuộc team"]:::user
  end
  CORE -- "bản mới, bộ test" --> CS
  CS -- "phản hồi hằng ngày" --> CORE
  EMB --- USERS
  SME --- USERS
  classDef gap stroke:#d81f14,stroke-width:2px,stroke-dasharray:5 3,color:#d81f14
  classDef later stroke:#888,stroke-dasharray:2 2,color:#666
  classDef user fill:#f1f3f5,stroke:#bbb
```

Viền liền: đang có · viền đỏ đứt: còn thiếu hiện tại · viền xám chấm: thiếu trong 6 tháng tới.

| Vai trò | Hiện tại: có / thiếu | Sau 6 tháng: cần có / còn thiếu | Trách nhiệm |
| --- | --- | --- | --- |
| PM | Có | Cần có | Mục tiêu, stakeholder, số liệu pilot, RACI |
| Kỹ sư AI / backend | Có | Cần có | Agent, prompt, kết nối CRM |
| Kỹ sư AI nhúng tại CSKH (Linh) | Có (nhúng 3 ngày/tuần) | Cần có | Sửa nháp theo phản hồi trong ngày, đào tạo tổng đài viên |
| Data analyst | Có | Cần có | Dữ liệu ticket, đo thời gian xử lý và tỷ lệ nháp dùng được |
| Kỹ sư hạ tầng model nội bộ (MLOps) | **Thiếu** | Cần có | Chạy model nội bộ, che dữ liệu, log 12 tháng |
| Chuyên gia nghiệp vụ CSKH | **Thiếu** | Cần có | Bộ 300 ticket chuẩn, chấm chất lượng, cầu nối với tổng đài viên |
| Kỹ sư đánh giá chất lượng AI | **Thiếu** | Cần có | Bộ đánh giá tự động chạy mỗi lần đổi prompt hoặc model |
| Kỹ sư bảo mật AI | Chưa cần | Còn thiếu · dùng chung với Khối Bảo mật | Rà soát rủi ro dữ liệu, prompt injection khi mở rộng |
| Kỹ sư triển khai thứ 2 | Chưa cần | Còn thiếu · khi mở rộng toàn Khối | Hỗ trợ các nhóm tổng đài mới |

## Thứ tự bổ sung 3 vị trí

| Thứ tự | Vị trí | Tự tuyển / thuê ngoài / hợp tác | Vì sao cần lúc này |
| ---: | --- | --- | --- |
| 1 | Kỹ sư hạ tầng chạy model nội bộ (MLOps) | Tự tuyển; 2 tháng đầu mượn 1 người của Khối CNTT | Bảo mật không cho dữ liệu khách hàng ra API ngoài. Chưa có hạ tầng nội bộ thì không qua thẩm định, không pilot được, nên phải đứng trước hai vị trí kia. |
| 2 | Chuyên gia nghiệp vụ CSKH (tổ trưởng kỳ cựu) | Hợp tác: điều chuyển nội bộ, 50% thời gian | Viết và chấm bộ 300 ticket chuẩn, biết câu nào nhạy cảm. Là người của Khối CSKH nên nói chuyện được với tổng đài viên. Cần trước ngày pilot 11/01. |
| 3 | Kỹ sư đánh giá chất lượng AI | Tự tuyển; thuê ngoài 6 tháng nếu chưa có headcount | Hiện kỹ sư tự chấm sản phẩm của mình. Cần bộ đánh giá chạy mỗi lần đổi prompt hoặc model trước khi mở rộng ra toàn Khối; trong pilot, chuyên gia nghiệp vụ chấm tạm. |
