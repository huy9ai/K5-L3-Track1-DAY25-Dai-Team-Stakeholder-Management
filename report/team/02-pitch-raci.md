# Bài 2 · Pitch kết luận trước và RACI

> **Dự án:** Trợ lý AI đặt vé Zalo cho Nhà xe Đồng Hành (thử nghiệm, chuẩn bị pilot Mức 0 → Mức 1).

## Stakeholder chính

- Người / vai trò: **Chủ Nhà xe Đồng Hành / Giám đốc**. Đây là người duyệt pilot 60 ngày và ngân sách (Champion 1 ở [Bài 1](01-stakeholder.md)).
- Mối lo chính: AI trả lời sai giờ xe hoặc sai tuyến, hoặc khách tưởng đã được giữ chỗ. Khi đó khách ra bến nhầm giờ hoặc không có ghế, nhà xe **mất uy tín và mất khách quen**. Ngoài ra anh/chị lo chi phí vượt **2.500đ/ca** mà tổng đài vẫn không bớt tải.

## Pitch của nhóm · tối đa nửa trang

- **Kết luận / đề xuất:** Đề xuất anh/chị **duyệt pilot 60 ngày ở Mức 0 trên 4 tuyến cố định**. Ở mức này AI chỉ đọc tin Zalo, điền sẵn 9 trường đặt vé và soạn nháp tối đa 2 câu. **Nhân viên duyệt 100% tin trước khi gửi** và AI không bao giờ tự chốt vé.
- **Lý do:** (1) Nhân viên đỡ phải gõ tay 9 trường vào giờ cao điểm, hướng tới mục tiêu phản hồi **≤ 3 phút/ca**. (2) Rủi ro báo sai đã được chặn, vì tin nào đến khách cũng phải qua người duyệt và luôn ghi "chờ nhân viên xác nhận". (3) Chi phí có trần **≤ 2.500đ/ca**, đi kèm điều kiện dừng rõ ràng.
- **Bằng chứng:** Bản v2 đạt **20/24 ca (83,3%)** và **0 lỗi nghiêm trọng**, tức chưa ca nào báo sai giờ xe (kết quả Lab 21). Bộ 24 ca này còn nhỏ, nên trong pilot nhóm đo hằng tuần trên log thật đã che số điện thoại 4 chỉ số: tỷ lệ nháp phải sửa (dừng nếu **> 25%**), thời gian phản hồi mỗi ca, tỷ lệ khiếu nại (**< 1%**) và chi phí mỗi ca. Song song, nhóm mở rộng bộ đề **từ 24 lên 200 ca** và chỉ xin lên Mức 1 khi vượt **cổng ≥ 85–90%**.
- **Việc cần quyết định:** **Trước khi bắt đầu tuần 1**, Chủ nhà xe cần chốt hai việc: (1) duyệt phạm vi pilot (60 ngày, 4 tuyến, Mức 0) kèm trần chi phí 2.500đ/ca; (2) giao Trưởng ca tổng đài phân ca duyệt nháp. Riêng việc lên Mức 1, nhóm sẽ trình lại ở **mốc ngày 30** kèm số đo.

**Phản biện có khả năng gặp:** "Đúng 83,3% nghĩa là cứ 6 tin thì sai 1. Nếu khách ra bến nhầm giờ thì ai chịu, và tôi phải trả tiền cho một công cụ còn sai?"

**Câu trả lời:**
- Ở Mức 0, sai sót của AI không đến được khách. Mọi nháp đều qua nhân viên và luôn ghi "chờ nhân viên xác nhận", không bao giờ ghi "đã đặt". Trong 4 ca chưa đạt cũng không có ca nào là lỗi nghiêm trọng.
- Nhóm cam kết **tạm dừng ngay và chuyển về trực tay** nếu xảy ra một trong các trường hợp sau: có tin sai giờ hoặc sai tuyến lọt đến khách, lộ số điện thoại khách, tỷ lệ sửa nháp vượt 25%, hoặc chi phí vượt 2.500đ/ca.
- Mỗi tuần anh/chị nhận báo cáo 4 chỉ số để tự quyết định có đi tiếp hay không.

## RACI · 6 dòng

R: thực hiện · A: chịu trách nhiệm cuối · C: hỏi ý kiến **trước** khi làm · I: thông báo **sau** khi làm. Mỗi dòng đúng một A, ít nhất một R; AI không là A. Với việc của dự án, R và A thuộc team; stakeholder chỉ là A ở quyết định thuộc quyền của họ và cần được xác nhận.

| Công việc / quyết định | R | A | C | I |
| --- | --- | --- | --- | --- |
| Chốt phạm vi pilot Mức 0 và tiêu chí đo (4 tuyến, 9 trường, 4 chỉ số, ngưỡng dừng) để trình Chủ nhà xe | Huy | Nguyên (Trưởng nhóm) | Trưởng ca tổng đài | Tuấn |
| Mở rộng bộ đề 24 → 200 ca và chấm lại trước khi xin lên Mức 1 | Tuấn | Nguyên (Trưởng nhóm) | Nhân viên tổng đài (gửi tin khách hỏi khó) | Trưởng ca tổng đài |
| Giới hạn quyền AI trên Zalo OA (chỉ đọc và soạn nháp), che số điện thoại trong log, gắn nhãn AI | Tuấn | Nguyên (Trưởng nhóm) | Admin Zalo OA / Bên phần mềm vé | Chủ nhà xe |
| Theo dõi 4 chỉ số hằng tuần và gửi báo cáo | Huy | Nguyên (Trưởng nhóm) | Trưởng ca tổng đài | Chủ nhà xe |
| **Tạm dừng hệ thống** khi có tin sai giờ/tuyến lọt đến khách, lộ số điện thoại hoặc tỷ lệ sửa > 25% | Tuấn (tắt nháp AI), Huy (khoanh ca lỗi từ log) | Nguyên (Trưởng nhóm) | — (dừng ngay, không chờ hỏi ý kiến) | Chủ nhà xe, Trưởng ca tổng đài, Admin Zalo OA |
| **Xin quyết định dùng chính thức** sau 60 ngày | Nguyên, Huy (chuẩn bị hồ sơ: số đo 60 ngày và kết quả 200 ca) | **Chủ nhà xe** | Trưởng ca tổng đài, Admin Zalo OA | Tuấn, Nhân viên tổng đài |

Ở dòng cuối, team chỉ **chuẩn bị hồ sơ**, còn quyền duyệt dùng chính thức thuộc Chủ nhà xe. Nhóm sẽ xác nhận phân công này với Chủ nhà xe trước tuần 1. Dòng tạm dừng không có C, vì dừng an toàn phải làm ngay rồi báo sau.

Pitch cá nhân 3 câu cho stakeholder khác được làm trong buổi: [phiếu nháp](../working/02-pitch-ca-nhan.md).
