# PREMISE.md — Giả định và quyết định của LAB-5

> Chỉ ghi những gì LAB-5 tự thêm/tự chốt khi phá backlog, khác với LAB-4 — không lặp lại các giả
> định LAB-4 đã có sẵn:
> - **`ADR-0001`** — quyết định kiến trúc của LAB-4 về việc số lượng tạm giữ (保留数量, lúc kiểm
>   hàng nhập có dòng hàng chưa được chấp nhận hẳn) sinh ra bản ghi tồn kho ở trạng thái nào.
> - **`AS-01`** — giả định của LAB-2 (prototype trước LAB-4): không chặn và không tự hoàn tất lịch
>   hẹn nhập hàng dựa theo 予定行数 (số dòng hàng dự kiến).
> - **`AS-02`** — giả định của LAB-2: hạn dùng còn lại tính theo **số ngày**, khác RFP tính theo
>   **tỉ lệ**.
>
> Cả ba đã ghi sẵn trong tài liệu **LAB-4** `trang-thai-quyet-dinh.md` (tên đầy đủ: "Trạng thái
> quyết định — cái gì đã chốt, cái gì còn chờ", repo `yuki-lab2-prototype`, mục §3 và §4) — xem
> trực tiếp file đó, không chép lại nội dung ở đây.

---

## 1 · Spec sửa/thêm so với LAB-4

| Mục | Sửa/thêm | So với LAB-4 | Issue |
|---|---|---|---|
| `SCR-D4-03` (ピッキング・積込検証 — Xếp hàng và kiểm chứng) mục D-0, dòng ghi chú lịch sử khi bị chặn | Sửa luồng: ghi lịch sử ở cả 4 nhánh chặn | LAB-4 chỉ ghi 2/4 nhánh, câu mô tả nói sai thực tế | `#14` |
| `SCR-D4-05` (配送確認（POD）— Xác nhận giao hàng) trường vị trí giao hàng (位置情報) | Giữ tuỳ chọn, gắn cờ sai lệch | LAB-4 để tuỳ chọn dù RFP (`FR-OUT-06`) bắt buộc | `#16` |
| Giao dịch nguyên tử + chống gửi lại, chạm 3 màn: `SCR-D1-03` (隔離品一覧・処分判定 — Cách ly và phán quyết), `SCR-D4-01` (受注登録・引当 — Đặt hàng và phân bổ), `SCR-D4-03` (ピッキング・積込検証 — Xếp hàng và kiểm chứng) | Thêm yêu cầu: bọc giao dịch, thêm `requestKey` cho `SCR-D4-01` | LAB-4 chỉ đánh dấu `[TBD]`, chưa có hướng xử lý | `#23` |
| `SCR-D5-01` (ルート計画・公開 — Lập tuyến và công bố) vùng E, cột lý do đơn chưa gán tuyến | Giữ "cần thiết kế thêm" | LAB-4 hứa hiển thị nhưng DB chưa có chỗ lưu dữ liệu này | `#20` |

## 2 · Giả định LAB-5 tự chốt

| Giả định | Ảnh hưởng | So với LAB-4/LAB-1 |
|---|---|---|
| `ADR-0001` (quyết định trạng thái tồn kho của 保留数量/số lượng tạm giữ) tách riêng thành issue `#24`, không gộp vào `#8` | Khách đổi hướng thì chỉ sửa lại `#24` | `ADR-0001` còn ở trạng thái Proposed, khách chưa duyệt |
| 6 màn ưu tiên P0 khác của LAB-1 không đưa vào backlog | 0 issue cho các màn này | Chưa có screen spec LAB-4 |
| Đội hình giả định: **3 dev + 1.5 QA** | Dùng tính năng lực/sprint — xác nhận 3 sprint hiện tại là đủ | LAB-1 không cho số thật (file `05_Resource plan` chưa có) |

## 3 · Hướng đã chốt khi break task

| Vấn đề | Chốt | So với LAB-4 |
|---|---|---|
| `FR-SCH-02` (giới hạn giờ lái xe — không phải một màn, là ràng buộc kiến trúc) gộp hay tách epic | **Tách epic riêng** (`#7`) | LAB-4 nói hai hướng khác nhau (ADR xếp gộp vào `/routes`, kiến trúc xếp tầm hệ thống) |
| Độ hạt chia issue | **Thô** — 1 issue = 1 cụm chức năng | LAB-4 chỉ nhóm theo vùng màn, không quy định mức hạt backlog |
| `SCR-D1-01` (入荷予約管理 — Quản lý lịch hẹn nhập hàng) tách hay gộp vào `SCR-D1-02` (入荷検品・受入登録 — Nhập kiểm phẩm, nhập hàng) | Gộp phần tạo mới vào `#9`, tách phần sửa/huỷ thành `#10` | LAB-4 gộp chung 1 trang (`/inbound`) nhưng ma trận truy vết liệt là 2 màn riêng |
| Nhãn nguồn trích dẫn trong 6 file LAB-5 | Rút gọn còn `[RFP tr.N · Mã]` | LAB-4 dùng 6 nhãn nguồn + 3 dấu trạng thái phức tạp hơn |
