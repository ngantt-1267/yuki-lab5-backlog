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

| Spec (mã/file) | Thêm/Bỏ/Sửa | Trước → sau | Vì sao | Issue bị ảnh hưởng |
|---|---|---|---|---|
| `SCR-D4-03` (ピッキング・積込検証 — Xếp hàng và kiểm chứng) mục D-0, dòng ghi chú lịch sử khi bị chặn | Sửa | LAB-4 chỉ ghi lịch sử ở 2/4 nhánh chặn → sửa luồng để ghi lịch sử ở cả 4 nhánh chặn | Câu mô tả gốc nói "mọi lần chặn đều ghi lịch sử" nhưng luồng xử lý thật không khớp — chỉ 2/4 nhánh gọi được hàm ghi lịch sử, 2 nhánh còn lại return sớm trước khi tới bước ghi (phát hiện khi break `#14`) | `#14` |
| `SCR-D4-05` (配送確認（POD）— Xác nhận giao hàng) trường vị trí giao hàng (位置情報) | Sửa (gắn cờ, chưa sửa code) | LAB-4 để trường này tuỳ chọn → giữ nguyên tuỳ chọn, gắn cờ sai lệch | RFP (`FR-OUT-06`) liệt vị trí giao hàng là một khoá bằng chứng POD bắt buộc phải có, nhưng thiết kế LAB-4 để tuỳ chọn — ràng buộc RFP bị bỏ sót | `#16` |
| Giao dịch nguyên tử + chống gửi lại, chạm 3 màn: `SCR-D1-03` (隔離品一覧・処分判定), `SCR-D4-01` (受注登録・引当), `SCR-D4-03` (ピッキング・積込検証) | Thêm | LAB-4 chỉ đánh dấu `[TBD]`, chưa có hướng xử lý → thêm yêu cầu bọc giao dịch nguyên tử, thêm `requestKey` chống gửi lại cho `SCR-D4-01` | Chỗ hở phát hiện khi break — `kien-truc-he-thong.md` §6 (bảng "Một giao dịch?") và §7 (chống gửi lại) để trống nhiều bước ghi không khoá giao dịch ở ba màn này | `#23` |
| `SCR-D5-01` (ルート計画・公開 — Lập tuyến và công bố) vùng E, cột lý do đơn chưa gán tuyến | Sửa (giữ nguyên hướng "cần thiết kế thêm") | LAB-4 hứa hiển thị cột lý do → giữ nguyên "cần thiết kế thêm", chưa code | Chỗ hở phát hiện khi break — bảng `allocation_block` hiện chỉ ghi lý do loại lô ra khỏi phân bổ, chưa có chỗ lưu lý do một đơn đã phân bổ nhưng chưa xếp được vào tuyến nào | `#20` |

## 2 · Giả định LAB-5 tự chốt

| Giả định | Chỗ spec/RFP để ngỏ | Ảnh hưởng tới issue/estimate |
|---|---|---|
| `ADR-0001` (quyết định trạng thái tồn kho của 保留数量/số lượng tạm giữ) tách riêng thành issue `#24`, không gộp vào `#8` | `ADR-0001` còn ở trạng thái `提案` (Proposed), khách Yuki chưa phê duyệt — LAB-4 chưa chốt hướng xử lý cuối cùng | Nếu khách chọn hướng khác A thì chỉ cần sửa lại `#24`, không phải mở lại `#8` (đã Done) |
| 6 màn ưu tiên P0 khác của LAB-1 không đưa vào backlog LAB-5 | Các màn này chưa có screen spec LAB-4 — RFP/LAB-1 có nhắc tới nhưng LAB-4 chưa thiết kế chi tiết | 0 issue cho các màn này trong backlog/estimate LAB-5 — đưa vào sẽ là tự ý mở rộng phạm vi ngoài những gì LAB-4 đã thiết kế |
| Đội hình giả định: **3 dev + 1.5 QA** | LAB-1 (`Effort Estimation.xlsx`, mục "Overall Assumptions") không chốt sẵn số dev/QA, hẹn ở file `05_Resource plan` không có trong bộ deliverable | Dùng để tính năng lực/sprint trong `progress-report.md` — xác nhận 3 sprint hiện tại đủ năng lực cho cả backlog (trừ Sprint 3 vượt nhẹ dev ~7 giờ, không đáng kể) |

## 3 · Hướng đã chốt khi break task

| Vấn đề | Các phương án ở LAB-4 | Phương án chốt | Vì sao |
|---|---|---|---|
| `FR-SCH-02` (giới hạn giờ lái xe — không phải một màn, là ràng buộc kiến trúc) gộp vào epic `/routes` hay tách epic riêng | Hai nguồn LAB-4 nói hai hướng khác nhau: ADR xếp gộp vào `/routes`, trong khi tài liệu kiến trúc lại xếp ở tầm hệ thống | **Tách epic riêng** (`#7`) | 4 lý do cộng dồn (chi tiết ở `task-breakdown.md` Phần 3): ảnh hưởng tầm kiến trúc (đổi schema `route.rule_version`), effort khác hẳn CRUD thường, bị chặn cứng bởi Q&A No.10 chưa trả lời, rủi ro pháp lý nếu tự suy diễn sai ngưỡng giờ lái xe |
| Độ hạt chia issue | LAB-4 chỉ nhóm theo vùng màn (A/B/C...), không quy định mức hạt backlog | **Thô** — 1 issue = 1 cụm chức năng cố kết trong một khu màn | Đòn bẩy lớn nhất để kịp deadline 2026-11-29, và giữ tổng số issue trong dải mục tiêu 20–35 |
| `SCR-D1-01` (入荷予約管理 — Quản lý lịch hẹn nhập hàng) tách hay gộp vào `SCR-D1-02` (入荷検品・受入登録) | LAB-4 gộp chung một trang `/inbound`, nhưng `ma-tran-truy-vet.md` lại liệt là 2 màn riêng | Gộp phần tạo mới vào `#9`, tách phần sửa/huỷ/lọc lịch hẹn thành `#10` | Phần tạo mới đã có thiết kế trọn vẹn (overlay H); phần sửa/huỷ/lọc lịch hẹn chưa có cả thiết kế lẫn mã — hai mức sẵn sàng khác hẳn nhau, tách ra để không ước lượng sai effort |
| Nhãn nguồn trích dẫn trong 6 file LAB-5 | LAB-4 dùng 6 nhãn nguồn + 3 dấu trạng thái, phức tạp hơn | Rút gọn còn `[RFP tr.N · Mã]` | Giảm phức tạp, vẫn đủ dùng cho phạm vi độ hạt thô của backlog LAB-5 |
