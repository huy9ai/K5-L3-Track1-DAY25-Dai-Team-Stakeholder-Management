# Bài 3 · Thiết kế AI team

> Nộp 1 trang hoặc 1 slide gồm sơ đồ team và bảng thứ tự tuyển.

- **Giai đoạn dự án:** Thử nghiệm. Bản v2 đạt 20/24 ca (83,3%), 0 lỗi nghiêm trọng; đang chuẩn bị pilot 60 ngày Mức 0 → Mức 1 tại Nhà xe Đồng Hành, 4 tuyến cố định.
- **Kiến trúc:** Tập trung — **lý do:**
  - *Giai đoạn:* mới có 1 sản phẩm cho 1 khách hàng là nhà xe, team 3 người. Chia người AI vào nhiều team lúc này không có team nào để nhúng.
  - *Nhu cầu phối hợp:* cả nhóm phải dùng chung một bộ đề (mở rộng từ 24 lên 200 ca), một cách chấm và một cổng ≥ 85–90% trước khi xin Mức 1. Phối hợp bên ngoài chủ yếu với trưởng ca tổng đài (phản hồi ca sai hằng tuần) và admin Zalo OA (quyền đọc, che SĐT).
  - *Lợi ích:* sửa prompt, chạy lại bộ đề và ra bản mới trong cùng một nhóm, không phải chờ bên khác; dễ biết ai chịu trách nhiệm khi AI soạn sai.
  - *Hạn chế cần quản lý:* team ngồi xa quầy tổng đài nên dễ hiểu sai cách khách nhắn thật ("chủ nhật này", "10h đêm"). Cách xử lý: lấy ca thực tế mỗi tuần qua người hợp tác ở vị trí 1. Khi mở cho 5–8 nhà xe, team tập trung sẽ thành nút cổ chai; mốc tháng 6 xem lại để chuyển sang kết hợp.
- **Loại team theo Team Topologies:** Stream-aligned. Team sở hữu trọn một dòng giá trị cho người dùng là nhân viên tổng đài, không làm nền tảng chung cho team khác — **mục tiêu team sở hữu:**
  - *Đầu ra:* mỗi tin nhắn Zalo có bản nháp ≤ 2 câu, đúng 1 trong 4 ý định và đủ 9 trường đặt vé; đạt ≥ 90% trên bộ 200 ca, 0 lỗi nghiêm trọng, nhân viên duyệt xong ≤ 3 phút/ca.
  - *Phạm vi trách nhiệm:* prompt và model, bộ đề và cách chấm, che SĐT trong log, nhãn "AI soạn – chờ nhân viên chốt", nút tạm dừng. Ngoài phạm vi: chốt vé/giữ chỗ (nhân viên tổng đài), cấp quyền Zalo OA (admin OA), lịch chạy xe (quản lý điều hành).

## Sơ đồ và vai trò

```mermaid
flowchart LR
    Khach["Khách nhắn Zalo"] --> OA["Zalo OA · admin OA (bên nhà xe)"]
    OA --> AI
    subgraph Team["Team Dai · stream-aligned"]
        PM["PM / trưởng nhóm · có"]
        AI["Kỹ sư AI: prompt + trích 9 trường · có"]
        QA["Chấm bộ đề · có, kiêm nhiệm"]
        PM --> AI
        QA --> AI
    end
    AI --> Nhap["Bản nháp ≤ 2 câu"]
    Nhap --> NV["Nhân viên tổng đài duyệt rồi gửi"]
    Nhan["① Người gắn nhãn ca thật · thiếu"] -.-> QA
    NV -.ca sai.-> Nhan
    BM["② Bảo mật dữ liệu + quyền OA · thiếu"] -.-> OA
    TH["③ Kỹ sư tích hợp OA / bảng ghế · cần trong 6 tháng"] -.-> OA
```

Nét liền: vai trò đang có. Nét đứt: vai trò còn thiếu, số trong vòng tròn là thứ tự bổ sung.

| Vai trò | Hiện tại: có / thiếu | Sau 6 tháng: cần có / còn thiếu | Trách nhiệm |
| --- | --- | --- | --- |
| PM / trưởng nhóm | Có | Cần có | Chốt phạm vi pilot, làm việc với chủ nhà xe, quyết định dừng/tiếp |
| Kỹ sư AI (prompt, trích 9 trường) | Có | Cần có | Sửa prompt, ra bản v3, v4; chạy lại bộ đề trước mỗi lần đổi |
| Chấm bộ đề / QA | Có, kiêm nhiệm | Cần có, chuyên trách khi bộ đề lên 200 ca | Chấm đúng/sai theo 4 ý định + 9 trường, đánh dấu lỗi nghiêm trọng |
| Người gắn nhãn ca thực tế từ tổng đài | Thiếu | Cần có | Gom tin nhắn khó, sai từ tổng đài thành ca mới cho bộ đề |
| Bảo mật dữ liệu + quyền Zalo OA | Thiếu | Cần có | Giới hạn quyền đọc/trả lời nháp, che SĐT trong log, quy trình tạm dừng |
| Kỹ sư tích hợp Zalo OA / phần mềm vé | Thiếu | Cần có (nếu ngày 90 quyết định nối bảng ghế) | Nối lịch xe, bảng ghế; chuẩn bị chạy cho 5–8 nhà xe |

## Thứ tự bổ sung 3 vị trí

| Thứ tự | Vị trí | Tự tuyển / thuê ngoài / hợp tác | Vì sao cần lúc này |
| ---: | --- | --- | --- |
| 1 | Người gắn nhãn ca thực tế (trưởng ca hoặc 1–2 nhân viên tổng đài) · từ tuần 1 | Hợp tác bán thời gian với nhà xe | Trở ngại lớn nhất bây giờ là chỉ có 24 ca, chưa đủ để vượt cổng 85–90% và xin Mức 1. Ca khó thật chỉ có ở tổng đài, người ngoài không tự tạo được. Vị trí này cũng xử lý mối lo "sửa nháp nhiều hơn tự nhắn" của nhân viên (Bài 1). |
| 2 | Người phụ trách bảo mật dữ liệu + quyền Zalo OA · trước ngày 30 | Thuê ngoài, tư vấn ngắn hạn | Phải xong trước khi mở Mức 1, vì admin OA là người thận trọng (Bài 1) và lo lộ SĐT khách. Đây là việc làm một lần (thiết lập quyền, che SĐT, nhãn AI, nút dừng) nên thuê ngoài rẻ hơn tuyển. Xếp sau vị trí 1 vì ở Mức 0 nhân viên vẫn gửi tay, chưa mở quyền tự trả lời. |
| 3 | Kỹ sư tích hợp Zalo OA / phần mềm vé · tháng 3–6 | Tự tuyển | Chỉ cần khi ngày 90 quyết định nối bảng ghế và mở cho 5–8 nhà xe. Việc tích hợp phải bảo trì lâu dài với nhiều nhà xe nên cần người trong team. Tuyển sớm hơn thì chưa có việc vì pilot chưa chứng minh được độ chính xác. |
