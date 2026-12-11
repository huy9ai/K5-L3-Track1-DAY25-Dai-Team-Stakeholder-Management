# Phân Công & Điều Phối Lab Day 25 · Team & Stakeholder Management

> **Nguyên tắc cốt lõi:** **3 người chạy 3 luồng song song từ đầu đến cuối — không đợi nhau, không họp bàn dài, không so bản của ai tốt hơn.** Mọi điểm cần chốt đều có **1 người tự quyết (Decision Owner)**.

---

## Điểm đồng bộ duy nhất (1 phút đầu giờ)

**Tôi (Bạn)** nhắn đúng 4 dòng vào chat nhóm (tự chốt luôn, không vote) + gửi link fork repo:
1. **Tên nhóm & dự án + việc AI hỗ trợ:** *(1 câu)*
2. **Người dùng trực tiếp & người có quyền quyết định:** *(ai)*
3. **Giai đoạn hiện tại:** *(ý tưởng / thử nghiệm / đang dùng)*
4. **Vấn đề cần xử lý tiếp:** *(1 quyết định / trở ngại)*

> **Ngay sau tin nhắn này, cả 3 người tách ra chạy thẳng luồng riêng của mình đến lúc xong.**

---

## Luồng 1 · Tôi (Bạn) — Lead, Bài 1 (20đ) & Đóng gói nộp bài

- **Quyền tự quyết:** Chốt đề tài/context dự án; chốt danh sách stakeholder, ma trận 4 ô, Top 2 Champion/Blocker và chiến lược Bài 1.
- **Việc làm thẳng một mạch:**
  1. Fork repo theo mẫu `K5-<Level/Lop>-Track1-DAY25-<TenNhom>-Team-Stakeholder-Management` (nên cho mỗi người làm trên file/nhánh riêng để khỏi conflict).
  2. Điền bảng **Chuẩn bị dự án của nhóm** trong [README.md](README.md) và thông tin chung trong [TEAM.md](TEAM.md).
  3. Hoàn thành **Bài 1** trong [report/team/01-stakeholder.md](report/team/01-stakeholder.md) (gọn trong **1 trang hoặc 1 ảnh**):
     - Liệt kê ≥ 6 stakeholder (bao phủ: người quyết định, người dùng, nguồn dữ liệu, người bị ảnh hưởng, kỹ thuật/bảo mật).
     - Xếp ma trận 4 ô (*Ảnh hưởng* × *Quan tâm*), ghi thái độ (*ủng hộ / trung lập / thận trọng / phản đối*) và *Được / Mất*.
     - Chọn Top 2 Champion & Top 2 người thận trọng/Blocker (nếu chưa đủ thì ghi rõ giải thích).
     - Viết bảng chiến lược: mỗi người quan trọng có **Mối lo + Hành động cụ thể + Thời điểm** (không ghi chung chung).
  4. Tự điền phần cá nhân của mình:
     - 4 con số điểm (1–5) vào [report/working/04-diem-ca-nhan.md](report/working/04-diem-ca-nhan.md).
     - Pitch 3 câu vào [report/working/02-pitch-ca-nhan.md](report/working/02-pitch-ca-nhan.md).
     - Mục cá nhân `HoVaTenKhongDau-MSSV` + bảng **Sử dụng AI** trong [TEAM.md](TEAM.md).
  5. Cuối cùng: Kiểm tra đủ file theo checklist bên dưới, commit & push bản cuối lên GitHub, gửi link repo cho Huy và Tuấn tự nộp LMS.

---

## Luồng 2 · Huy — Bài 2 (25đ) & Rà soát Rubric

- **Quyền tự quyết:** Tự chọn **1 stakeholder chính** hợp lý nhất với 4 dòng context (không cần đợi Bài 1), tự chốt nội dung pitch, phản biện và bảng RACI.
- **Việc làm thẳng một mạch:**
  1. Hoàn thành **Bài 2** trong [report/team/02-pitch-raci.md](report/team/02-pitch-raci.md):
     - Xác định 1 stakeholder chính + **mối lo cụ thể** gắn với tác động lên họ.
     - Viết Pitch kết luận trước (**tối đa nửa trang**): *(1) Kết luận/đề xuất ở đầu → (2) Lý do → (3) Bằng chứng có nguồn hoặc kế hoạch đo → (4) Ai quyết định gì, trước khi nào*.
     - Viết 1 phản biện sát mối lo + câu trả lời có hành động/bằng chứng.
     - Điền bảng **RACI 5–6 dòng** đúng 4 luật bắt buộc:
       - Có dòng **Tạm dừng hệ thống**.
       - Có dòng **Xin quyết định dùng chính thức**.
       - Mỗi dòng **đúng một `A`** (phải là người, **AI không bao giờ là A**) và **ít nhất một `R`**.
       - Việc nội bộ team thì `R` và `A` thuộc team; stakeholder chỉ là `A` ở quyết định thuộc quyền của họ. Phân biệt rõ `C` (hỏi trước) và `I` (báo sau).
  2. Tự điền phần cá nhân của mình:
     - 4 con số điểm (1–5) vào [report/working/04-diem-ca-nhan.md](report/working/04-diem-ca-nhan.md).
     - Pitch 3 câu vào [report/working/02-pitch-ca-nhan.md](report/working/02-pitch-ca-nhan.md).
     - Mục cá nhân `HoVaTenKhongDau-MSSV` trong [TEAM.md](TEAM.md).
  3. Nếu xong sớm trước khi Tôi push: Lướt nhanh [RUBRIC.md](RUBRIC.md) cho cả 4 bài để nhắc Owner bổ sung nếu sót tiêu chí chấm điểm (không sửa lại văn phong hay tranh luận).

---

## Luồng 3 · Tuấn — Bài 3 (25đ) & Bài 4 (20đ)

- **Quyền tự quyết:** Tự chốt kiến trúc team, Team Topologies, thứ tự bổ sung 3 vị trí (Bài 3) và chỗ lệch điểm, kế hoạch 30 ngày, năng lực cần nâng (Bài 4).
- **Lý do gộp 3 & 4:** Hai bài dùng chung dữ liệu về vai trò thiếu và vị trí cần tuyển — 1 người làm thẳng sẽ đồng bộ 100% và không phải chờ hỏi qua lại.
- **Việc làm thẳng một mạch:**
  1. Hoàn thành **Bài 3** trong [report/team/03-ai-team.md](report/team/03-ai-team.md) (gọn trong **1 trang hoặc 1 slide**):
     - Chọn kiến trúc (*tập trung / nhúng / kết hợp*) + giải thích theo giai đoạn, nhu cầu phối hợp, lợi ích và hạn chế cần quản lý.
     - Vẽ sơ đồ team (Mermaid hoặc ảnh đặt trong `report/team/`) + bảng vai trò hiện tại (có/thiếu) và sau 6 tháng.
     - Chọn loại team theo Team Topologies (*stream-aligned / platform / enabling / complicated-subsystem*) + mục tiêu đầu ra & phạm vi trách nhiệm.
     - Bảng thứ tự bổ sung **3 vị trí**: ghi rõ hình thức (*tự tuyển / thuê ngoài / hợp tác*) và lý do tại sao cần theo đúng thứ tự đó.
  2. Tự điền phần cá nhân của mình:
     - 4 con số điểm (1–5) vào [report/working/04-diem-ca-nhan.md](report/working/04-diem-ca-nhan.md).
     - Pitch 3 câu vào [report/working/02-pitch-ca-nhan.md](report/working/02-pitch-ca-nhan.md).
     - Mục cá nhân `HoVaTenKhongDau-MSSV` trong [TEAM.md](TEAM.md).
  3. Hoàn thành **Bài 4** trong [report/team/04-team-health-growth.md](report/team/04-team-health-growth.md) (gọn trong **1 trang**):
     - Lấy 4 con số điểm của Tôi và Huy từ `04-diem-ca-nhan.md` (nếu ai chưa điền kịp thì nhắn lấy 4 số trong 10 giây, không chờ họp).
     - Tính **trung bình** và **khoảng thấp–cao** cho 4 khía cạnh, chỉ ra **chỗ lệch lớn nhất** và 1 điều rút ra.
     - Chốt **2–3 điều cần cải thiện** + **Kế hoạch 30 ngày** (việc cụ thể + người phụ trách + dấu hiệu hoàn thành kiểm tra được).
     - Ghi rõ **1 năng lực cần nâng** (1 vai trò, trục *Technical / Business / Governance*, cấp hiện tại L1/L2/L3 → mục tiêu & việc học) và **1 vị trí cần tuyển hoặc hỗ trợ** (khớp với Bài 3).

---

## Checklist nộp bài (Theo `SUBMISSION.md` & `RULES.md`)

- [ ] Trưởng nhóm fork repo đúng tên `K5-<Level/Lop>-Track1-DAY25-<TenNhom>-Team-Stakeholder-Management`.
- [ ] Đủ 4 file trong `report/team/` (`01-stakeholder.md`, `02-pitch-raci.md`, `03-ai-team.md`, `04-team-health-growth.md`) đúng giới hạn trang/slide.
- [ ] Ảnh hoặc slide đính kèm (nếu có) nằm trong `report/team/` và có link từ file `.md` tương ứng.
- [ ] [TEAM.md](TEAM.md) có đủ họ tên, MSSV, vai trò, phân công, mục `INDIVIDUAL` của cả 3 người và khai báo sử dụng AI.
- [ ] Không commit `.env`, API key, token, mật khẩu hoặc dữ liệu nhạy cảm.
- [ ] Trưởng nhóm push commit cuối lên GitHub, kiểm tra TA mở được link.
- [ ] **Cả 3 người (Tôi, Huy, Tuấn)** tự dán **cùng link fork của trưởng nhóm** lên **Lab Submission Day 25 trên LMS** trước **23:59 ngày làm lab (UTC+7)** (không cần trình bày).
