---
title: Tổng quan Bán hàng: thu tiền bằng QR ngân hàng
nav_title: Tổng quan
description: Bán hàng (Blueky Lite) cho site không có WooCommerce thu tiền bằng mã VietQR, tự xác nhận khi tiền về và hỗ trợ sản phẩm, thuê bao, khách hàng.
---

Bán hàng là nhóm tính năng của addon Blueky Lite: bạn tạo yêu cầu thanh toán, gửi link cho khách, khách quét mã VietQR bằng ứng dụng ngân hàng và khoản thanh toán tự chuyển sang **Đã thanh toán** khi tiền về. Bạn không cần bấm gì thêm.

## Bán hàng làm được gì

Blueky Lite thu tiền bằng chuyển khoản ngân hàng, qua SePay. Mỗi khoản thanh toán có một mã riêng (tiền tố + số). Khách chuyển đúng nội dung có mã đó, SePay báo về site, site khớp mã và ghi nhận tiền.

Trên nền đó, bạn còn có:

- **Sản phẩm**: bán một lần hoặc thu theo kỳ, dán mã nhúng vào trang để khách tự mua hoặc đăng ký.
- **Thuê bao**: thu định kỳ, tự tạo khoản gia hạn trước hạn, nhắc khách bằng email, tạm khoá khi quá hạn.
- **Khách hàng**: danh sách khách gom từ mọi khoản thanh toán và thuê bao.
- **Giao dịch**: nhật ký tiền SePay báo về, để biết một khoản chưa khớp vì sao.
- **Ability MCP**: để trợ lý AI tạo và xử lý khoản thanh toán thay bạn.

::: caution Chỉ dùng cho site không có WooCommerce
Blueky Lite không kích hoạt được khi site đang chạy WooCommerce (thông báo **Không dùng cho site có WooCommerce**). Nếu bạn bật WooCommerce sau, addon tự tắt ở lần tải trang quản trị kế tiếp và có thông báo. Khoản thanh toán và cài đặt cũ vẫn được giữ. Site có WooCommerce nhận tiền bằng cổng thanh toán của WooCommerce.
:::

## Cần chuẩn bị gì

- **Mã bản quyền (License Key)** của Blueky đã nhập ở Blueky → License Key, rồi cài addon trong Blueky → Kho addon. Thiếu key, addon không kích hoạt được.
- Một tài khoản SePay (my.sepay.vn) đã liên kết ngân hàng nhận tiền.
- Khoản thu tính bằng đồng (VND).

## Các màn trong Bán hàng

Vào Blueky → Bán hàng. Màn **Thanh toán** có thanh tab; **Sản phẩm** và **Khách hàng** là hai mục riêng cùng nhóm, cũng hiện trên thanh tab.

| Tab hoặc mục | Dùng để | Trang hướng dẫn |
|---|---|---|
| Khoản thanh toán | Xem, lọc, xử lý từng khoản | [Quản lý khoản thanh toán](ban-hang-thanh-toan) |
| Tạo yêu cầu | Tạo khoản một lần hoặc thuê bao | [Tạo yêu cầu thanh toán](ban-hang-tao-yeu-cau) |
| Giao dịch | Xem tiền SePay báo về | [Xem giao dịch chuyển khoản](ban-hang-giao-dich) |
| Thuê bao | Theo dõi thu định kỳ | [Quản lý thuê bao](ban-hang-thue-bao) |
| Sản phẩm | Khai báo thứ bạn bán, mã nhúng | [Sản phẩm và mã nhúng](ban-hang-san-pham) |
| Khách hàng | Xem khách và lịch sử mua | [Khách hàng](ban-hang-khach-hang) |
| Cài đặt | Kết nối SePay, chế độ thử, thu định kỳ | [Cài đặt Bán hàng](ban-hang-cai-dat) |

## Bắt đầu từ đâu

::: steps
@step Kết nối SePay
Làm theo [Kết nối SePay](ban-hang-ket-noi-sepay): bấm **Kết nối SePay** hoặc nhập tay ngân hàng, số tài khoản, chủ tài khoản, rồi bật **Nhận chuyển khoản QR**.

@step Chạy thử không mất tiền
Bật **Chế độ thử** ở [Cài đặt Bán hàng](ban-hang-cai-dat), tạo một yêu cầu và bấm nút giả lập trên trang thanh toán.

@step Tạo yêu cầu thật
Tắt chế độ thử, rồi [tạo yêu cầu thanh toán](ban-hang-tao-yeu-cau) đầu tiên và gửi link cho khách.
:::

## Đi tiếp

::: cards 2
- [Quản lý khoản thanh toán](ban-hang-thanh-toan) {receipt} — Lọc, mở chi tiết, đánh dấu đã thanh toán
- [Khách nhận gì](ban-hang-khach-nhan-gi) {mail} — Trang thanh toán và email khách thấy
- [Sản phẩm và mã nhúng](ban-hang-san-pham) {package} — Cho khách tự mua trên trang
- [Dùng AI và FunnelKit](ban-hang-ai-funnelkit) {bot} — Ability MCP và email tự động
:::
