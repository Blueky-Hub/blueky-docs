---
title: Blueky Booking là gì và bắt đầu từ đâu
nav_title: Tổng quan
description: Blueky Booking cho khách đặt tour, đặt bàn nhà hàng và đặt lịch tư vấn ngay trên site. Xem việc nó làm được, điều kiện cần và đọc gì trước.
---

Blueky Booking là addon cho khách đặt chỗ trực tiếp trên site của bạn: đặt tour kèm thanh toán, đặt bàn nhà hàng, gọi món và đặt lịch tư vấn. Bạn bật những loại mình cần, nhập giờ giấc và giá một lần, còn việc nhận đơn, giữ chỗ và gửi email xác nhận do addon lo.

## Blueky Booking làm được gì

Addon có ba loại đặt chỗ, bật cùng lúc nhiều loại được. Mỗi loại có loại bài riêng và nhóm ô nhập riêng.

| Loại | Dùng cho | Một bài là | Khách làm gì |
|---|---|---|---|
| **Tour** | Bán tour có ngày đi, giá theo nhóm, đặt cọc | Một tour | Chọn ngày, số khách, điểm đón, dịch vụ thêm rồi thanh toán |
| **Nhà hàng** | Đặt bàn và gọi món | Một nhà hàng hoặc chi nhánh | Chọn ngày giờ và số khách, hoặc gọi món từ thực đơn |
| **Lịch tư vấn** | Lịch hẹn theo khung giờ, không trùng lịch | Một dịch vụ tư vấn | Chọn hình thức, chủ đề, ngày giờ |

Ngoài ba loại này còn có **Báo giá & hoá đơn**: bạn tự lập báo giá cho khách, gửi một đường dẫn để khách chấp nhận và thanh toán trực tuyến.

## Điều kiện cần

- Blueky plugin đang chạy và đã nhập Mã bản quyền (License Key). Cài Blueky Booking từ **Blueky → Kho addon**. Chưa có key thì addon không kích hoạt được.
- Plugin ACF để nhập giờ, giá và thông tin trên từng bài. Bảng lặp (bậc giá, điểm đón, lịch trình) cần ACF PRO; không có thì các ô đó là ô nhập từng dòng.
- WooCommerce là điều kiện của một số tính năng, không phải của tất cả:

| Tính năng | Cần WooCommerce không |
|---|---|
| Đặt tour qua giỏ hàng và thanh toán WooCommerce, màn **Lịch đặt tour** | Có |
| Gọi món và màn **Đơn gọi món** | Có |
| Đặt bàn, lịch hẹn | Không |
| Báo giá và hoá đơn | Không (không có WooCommerce thì thu tiền qua Blueky Lite) |
| Đặt tour khi site không có WooCommerce | Không: giá nhập ngay trên bài tour, khách trả qua Blueky Lite hoặc gửi yêu cầu |

Danh sách **Kho addon** vẫn ghi WooCommerce là plugin cần có cho Blueky Booking. Chi tiết cách thu tiền ở [Cách thu tiền và điều kiện](dat-dich-vu-thanh-toan).

## Bắt đầu từ đâu

::: steps
@step Chọn loại đặt chỗ
Mở **Cài đặt đặt chỗ**, tích các loại site nhận và các chức năng cần dùng. Xem [Bật loại đặt chỗ](dat-dich-vu-loai-dat-cho).

@step Tạo bài đầu tiên
Thêm một tour, một nhà hàng hoặc một dịch vụ tư vấn, điền giá hoặc giờ làm việc rồi đăng. Form đặt chỗ tự hiện trên bài.

@step Theo dõi đơn
Đơn mới hiện ở nhóm **Bán hàng** của Blueky. Xác nhận hoặc huỷ, khách nhận email báo ngay.
:::

## Đọc tiếp theo việc bạn làm

::: cards 2
- [](dat-dich-vu-loai-dat-cho) {settings} — Bật loại, chức năng và tuỳ chọn thanh toán tour.
- [](dat-dich-vu-tour-bai-tour) {map-pin} — Nhóm Tour: bài tour, giá, form, lịch đặt tour.
- [](dat-dich-vu-nha-hang) {utensils} — Nhóm đặt bàn và lịch hẹn: nhà hàng, tư vấn, gọi món.
- [](dat-dich-vu-bao-gia-danh-sach) {receipt} — Nhóm báo giá và hoá đơn gửi khách.
- [](dat-dich-vu-thanh-toan) {credit-card} — Cách thu tiền, giữ chỗ và điều kiện.
- [](dat-dich-vu-su-co) {wrench} — Thông báo lỗi thường gặp và cách xử lý.
- [](dat-dich-vu-mcp) {bot} — Điều khiển đặt dịch vụ bằng AI qua MCP.
:::
