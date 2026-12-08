---
title: Cách thu tiền, giữ chỗ và điều kiện WooCommerce
nav_title: Thanh toán và giữ chỗ
description: Biết từng loại đặt chỗ thu tiền qua WooCommerce hay Blueky Lite, khi nào cần WooCommerce, chỗ được giữ bao lâu và điều gì xảy ra khi khách không trả.
---

Blueky Booking thu tiền theo hai đường: giỏ hàng và thanh toán của WooCommerce, hoặc trang quét QR của Blueky Lite khi site không dùng WooCommerce. Trang này cho bạn biết từng tính năng đi đường nào, cần gì, và chỗ được giữ bao lâu trong lúc khách chưa trả.

## Mỗi tính năng thu tiền thế nào

| Tính năng | Đường thu tiền | Cần |
|---|---|---|
| Đặt tour, site có WooCommerce | Giỏ hàng và thanh toán WooCommerce, mọi cổng thanh toán của WooCommerce | WooCommerce, sản phẩm tour có bảng giá |
| Đặt tour, site không có WooCommerce | Trang quét QR của Blueky Lite; Blueky Lite chưa bật thì đơn là yêu cầu chờ xác nhận | Blueky Lite để thu tiền |
| Đặt bàn, lịch hẹn có trả trước | Trang quét QR của Blueky Lite | Blueky Lite đang bật có nhà cung cấp thanh toán |
| Đặt bàn, lịch hẹn không trả trước | Không thu trước; bạn xác nhận đơn | Không |
| Gọi món | Trang thanh toán WooCommerce | WooCommerce |
| Báo giá và hoá đơn | Đơn WooCommerce (có WooCommerce) hoặc trang QR của Blueky Lite (không có) | WooCommerce hoặc Blueky Lite |
| Báo giá định kỳ | Thuê bao qua Blueky Lite | Blueky Lite sẵn sàng thu theo thuê bao |

Khi site không có WooCommerce, quản trị viên được dùng màn **Báo giá** dù không có quyền xem đơn WooCommerce.

## Đặt tour với WooCommerce

Khách bấm **Đặt tour ngay**, tour vào giỏ và khách thanh toán trên trang thanh toán của WooCommerce. Số tiền trong giỏ chính là số **trả trước**: toàn bộ giá tour, hoặc phần cọc nếu tour có đặt cọc. Phần còn lại ghi vào đơn dưới dạng **Còn phải thu** để bạn theo dõi ở [Lịch đặt tour](dat-dich-vu-tour-lich).

- Mã giảm giá WooCommerce không áp cho dòng tour.
- Tiền cọc không hoàn lại: màn sửa đơn nhắc điều này và hỏi xác nhận trước khi hoàn tiền.
- Đơn WooCommerce ở trạng thái **Chờ thanh toán** giữ chỗ trong số phút của mục giữ hàng của WooCommerce, mặc định 60 phút nếu để trống. Quá thời gian đó đơn không còn giữ chỗ.
- Với tour giới hạn chỗ mỗi chuyến, số chỗ được kiểm lại lúc tạo đơn; hai khách bấm cùng lúc không lấy chung chỗ cuối.

## Đặt chỗ thu qua Blueky Lite

Trên site không dùng WooCommerce, cùng Blueky Lite, khoản trả trước đi theo các bước sau:

::: steps
@step Khách gửi form
Addon tạo đơn ở trạng thái **Chờ xác nhận** và một khoản thanh toán trong Blueky Lite.

@step Khách quét QR
Khách được chuyển tới trang trả tiền. Đơn giữ chỗ trong thời gian chờ.

@step Tiền về đủ
Đơn tự xác nhận và khách nhận email xác nhận.

@step Quá hạn mà chưa trả
Chỗ được nhả ngay. Mỗi 15 phút một tác vụ nền huỷ các đơn quá hạn cùng khoản thanh toán của chúng, không gửi email cho khách. Đơn đã trả một phần thì được giữ lại để bạn xử lý.
:::

Khách trả sau khi hết hạn giữ chỗ mà chỗ đã kín thì đơn không tự xác nhận: đơn vẫn **Chờ xác nhận** và khoản thanh toán có ghi chú để bạn xác nhận tay hoặc hoàn tiền. Khách trả khi đơn đã bị huỷ thì khoản thanh toán cũng có ghi chú để bạn liên hệ đặt lại hoặc hoàn tiền.

Thời gian giữ chỗ: đơn đặt bàn và lịch hẹn lấy theo ô **Giữ chỗ chờ thanh toán (phút)** của từng bài (5 đến 1440, mặc định 30); đơn tour không qua WooCommerce mặc định giữ 60 phút. Số tiền trả trước đặt ở **Số tiền trả trước (VND)** và **Tính theo** trên bài nhà hàng hoặc dịch vụ; xem [Nhà hàng: giờ mở cửa, sức chứa và đặt bàn](dat-dich-vu-nha-hang).

::: note Gợi ý trong ô Số tiền trả trước
Ô **Số tiền trả trước (VND)** có dòng gợi ý rằng tính năng này dành cho site không dùng WooCommerce. Blueky Lite phải đang bật và có nhà cung cấp thanh toán, nếu không form chạy như không trả trước.
:::

## Báo giá và hoá đơn

Có WooCommerce, mỗi lần khách bấm thanh toán, addon tạo một đơn WooCommerce cho khoản đó (hiện ở khối **Đơn thanh toán** của phiếu); đơn đã trả thì cộng vào **Đã thu**. Không có WooCommerce, khoản thanh toán tạo trong Blueky Lite và hiện ở khối **Thanh toán QR**. Phiếu chia 2 đợt thu theo đợt 1 (cọc) rồi đợt 2; phiếu định kỳ thu theo kỳ. Chi tiết ở [Trang báo giá của khách](dat-dich-vu-bao-gia-trang-khach).

Nếu bạn cần mọi thứ thu qua WooCommerce, hãy bắt đầu bằng [Bật loại đặt chỗ](dat-dich-vu-loai-dat-cho) và kiểm tra các tính năng cần WooCommerce trong bảng ở đầu trang.
