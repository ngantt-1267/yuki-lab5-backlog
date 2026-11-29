# Thêm ghi chú phạm vi vai trên form đăng ký đơn hàng (SCR-D4-01 受注登録・引当 — Đặt hàng và phân bổ, vùng B)

Một phần một màn — chỉ thêm một dòng text tĩnh (ghi chú phạm vi vai, B-5) vào form đã có sẵn ở
`/orders`. Không đổi API-ORD-01, không đổi API-ALC-01, không đụng màn nào khác.

Đây là thao tác CRUD thường: hiển thị thêm một trường tĩnh, validate cơ bản.

- Nguồn: `specs/05-screen-spec/scr-d4-01-dat-hang-va-phan-bo.md` dòng B-5.
- Definition of Done: dòng ghi chú `M_Y36` hiện đúng vị trí, đúng nội dung tiếng Nhật, không đè
  lên form khi màn hẹp.
