# PREMISE.md — Giả định và quyết định của LAB-5

> Chỉ ghi những gì LAB-5 tự thêm/tự chốt khi phá backlog, khác với LAB-4 — không lặp giả định
> LAB-4 đã có sẵn (`ADR-0001`, `AS-01`, `AS-02`...), xem trực tiếp `trang-thai-quyet-dinh.md` §3/§4.

---

## 1 · Spec sửa/thêm so với LAB-4

| Mục | Sửa/thêm | So với LAB-4 | Issue |
|---|---|---|---|
| `SCR-D4-03` mục D-0 (ghi lịch sử khi bị chặn) | Sửa luồng: ghi lịch sử ở cả 4 nhánh chặn | LAB-4 chỉ ghi 2/4 nhánh, câu mô tả nói sai thực tế | `#14` |
| `SCR-D4-05` trường vị trí giao hàng (位置情報) | Giữ tuỳ chọn, gắn cờ sai lệch | LAB-4 để tuỳ chọn dù RFP (`FR-OUT-06`) bắt buộc | `#16` |
| Giao dịch nguyên tử + chống gửi lại (`SCR-D1-03`/`D4-01`/`D4-03`) | Thêm yêu cầu: bọc giao dịch, thêm `requestKey` cho `D4-01` | LAB-4 chỉ đánh dấu `[TBD]`, chưa có hướng xử lý | `#23` |
| `SCR-D5-01` vùng E (lý do đơn chưa gán tuyến) | Giữ "cần thiết kế thêm" | LAB-4 hứa hiển thị nhưng DB chưa có chỗ lưu dữ liệu này | `#20` |

## 2 · Giả định LAB-5 tự chốt

| Giả định | Ảnh hưởng | So với LAB-4/LAB-1 |
|---|---|---|
| `ADR-0001` tách riêng thành issue `#24`, không gộp vào `#8` | Khách đổi hướng thì chỉ sửa lại `#24` | `ADR-0001` còn ở trạng thái Proposed, khách chưa duyệt |
| 6 màn P0 khác của LAB-1 không đưa vào backlog | 0 issue cho các màn này | Chưa có screen spec LAB-4 |
| Đội hình giả định: **3 dev + 1.5 QA** | Dùng tính năng lực/sprint — xác nhận 3 sprint hiện tại là đủ | LAB-1 không cho số thật (file `05_Resource plan` chưa có) |

## 3 · Hướng đã chốt khi break task

| Vấn đề | Chốt | So với LAB-4 |
|---|---|---|
| `FR-SCH-02` (giờ lái xe) gộp hay tách epic | **Tách epic riêng** (`#7`) | LAB-4 nói hai hướng khác nhau (ADR xếp gộp `/routes`, kiến trúc xếp tầm hệ thống) |
| Độ hạt chia issue | **Thô** — 1 issue = 1 cụm chức năng | LAB-4 chỉ nhóm theo vùng màn, không quy định mức hạt backlog |
| `SCR-D1-01` tách hay gộp vào `SCR-D1-02` | Gộp phần tạo mới vào `#9`, tách phần sửa/huỷ thành `#10` | LAB-4 gộp chung 1 trang nhưng ma trận truy vết liệt là 2 màn riêng |
| Nhãn nguồn trích dẫn trong 6 file LAB-5 | Rút gọn còn `[RFP tr.N · Mã]` | LAB-4 dùng 6 nhãn nguồn + 3 dấu trạng thái phức tạp hơn |
