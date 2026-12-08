---
title: Email không tới khách hoặc vào thư rác
nav_title: Email không tới khách
description: Khách không nhận được thư đặt chỗ, báo giá, phiếu hỗ trợ hay thanh toán, hoặc thư nằm trong thư rác. Cách tìm nguyên nhân và sửa SMTP, SPF, DKIM, DMARC.
---

Blueky Booking, Blueky Support và Blueky Lite gửi email bằng chức năng gửi thư của WordPress. Thư chỉ tới được khách khi site có cách gửi thư đáng tin cậy: nếu khách không nhận được thư hoặc thư vào mục thư rác, nguyên nhân gần như luôn nằm ở cách site gửi thư và ở bản ghi DNS của tên miền, không nằm ở nội dung thư.

## Xác định thư do nguồn nào gửi

Mỗi nguồn có công tắc và danh sách thư riêng, nên kiểm tra thư đó có thực sự được bật không trước khi tìm lỗi gửi:

- Đặt chỗ, báo giá, nhắc ngày đi tour: [Email Blueky Booking gửi đi](dat-dich-vu-email). Chỉ **Xác nhận** và **Huỷ** gửi thư cho khách; các trạng thái khác không gửi.
- Phiếu hỗ trợ: [Email thông báo của phiếu hỗ trợ](ho-tro-khach-hang-email-thong-bao). Sáu công tắc đều có thể đã tắt.
- Thanh toán và thuê bao: [Khách thấy và nhận gì khi thanh toán](ban-hang-khach-nhan-gi).

Nếu thư thuộc nguồn FunnelKit, xem [Tổng quan Email](email-tong-quan).

## Cách gửi thư của site

1. Cài một plugin SMTP hoặc dịch vụ gửi thư (nhà cung cấp gửi thư giao dịch qua SMTP hoặc API) và gửi thử một thư tới hộp thư của chính bạn.
2. Dùng địa chỉ gửi thuộc tên miền của site (ví dụ `[email protected]`), không dùng địa chỉ Gmail hay Yahoo làm địa chỉ gửi.
3. Gửi thử một thư tới địa chỉ khác nhà cung cấp, rồi kiểm tra thư nằm ở hộp thư đến hay thư rác.

Máy chủ hosting thường gửi thư trực tiếp từ địa chỉ IP dùng chung, nên rất hay bị đưa vào thư rác. Gửi qua dịch vụ gửi thư riêng là cách sửa hiệu quả nhất.

## Bản ghi DNS xác thực tên miền

Với tên miền của địa chỉ gửi, nhà cung cấp gửi thư sẽ đưa cho bạn các bản ghi cần thêm ở nơi quản lý DNS:

| Bản ghi | Tác dụng |
|---|---|
| **SPF** | Nói máy chủ nào được phép gửi thư thay tên miền của bạn |
| **DKIM** | Ký thư để hộp thư nhận biết thư không bị sửa |
| **DMARC** | Cho hộp thư nhận biết phải làm gì khi SPF hoặc DKIM không khớp |

Thêm đúng bản ghi nhà cung cấp đưa, chờ DNS cập nhật (thường vài giờ), rồi gửi thử lại.

## Thư bị chặn tại nhà cung cấp

Nếu nhật ký của nhà cung cấp ghi thư bị chặn (suppressed), địa chỉ nhận đã từng dội thư hoặc báo spam, nên nhà cung cấp không gửi nữa. Hỏi khách dùng địa chỉ khác, hoặc gỡ địa chỉ khỏi danh sách chặn nếu bạn chắc địa chỉ đúng.

## Bước tiếp theo

Nếu khách nhận quá nhiều thư hoặc thư tới dồn một lúc, xem [Email gửi dồn và việc hẹn giờ WP-Cron](email-gui-don-wp-cron). Nếu thư tới địa chỉ lạ, xem [Chặn email giỏ hàng bỏ dở do bot spam](email-chan-spam-gio-bo-do).
