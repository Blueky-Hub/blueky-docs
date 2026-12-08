---
title: Form đặt tour của khách và shortcode bk_booking
nav_title: Form đặt tour
description: Xem khách chọn ngày, số khách, điểm đón và thanh toán trên form đặt tour thế nào, khác nhau ra sao giữa site có và không có WooCommerce, và cách đặt form.
---

Form đặt tour hiện trên trang tour cho khách tự chọn ngày, số khách, điểm đón, dịch vụ thêm và cách thanh toán, với tổng tiền cập nhật ngay khi họ chọn. Trang này mô tả form để bạn biết khách thấy gì và đơn đi về đâu.

## Form xuất hiện ở đâu

- Trang tour tự hiện form ở cột bên phải, dưới tiêu đề **Đặt tour này**.
- Muốn đặt form chỗ khác, dùng shortcode `[bk_booking product="ID"]`. Bỏ `product` thì form dùng sản phẩm gắn ở ô **Form đặt tour** của bài hiện tại.
- Tắt chức năng **Đặt tour** trong [Cài đặt đặt chỗ](dat-dich-vu-loai-dat-cho) thì form ẩn và chặn cả đơn gửi thẳng.
- Người quản trị sẽ thấy dòng nhắc nếu sản phẩm hoặc bài tour chưa có bảng giá; khách thì không thấy gì.

## Các ô khách điền

| Ô | Ghi chú |
|---|---|
| **Chọn ngày** | Bắt buộc. Tối thiểu theo **Đặt trước tối thiểu**, tối đa hai năm. Nếu tour giới hạn chỗ, dòng dưới hiện "Còn N chỗ". |
| **Giờ khởi hành** | Chỉ hiện khi tour có giờ cho khách chọn. |
| **Loại tour** | **Tour riêng** hoặc **Ghép đoàn**, kèm giá "từ … / người"; chỉ hiện khi tour có cả hai. |
| **Người lớn**, **Trẻ em** | Giới hạn theo **Số khách tối đa mỗi đơn**. Ô **Trẻ em** có ghi chú tuổi nếu bạn đã nhập. |
| **Bảng giá theo người** | Mục mở ra xem được các bậc giá. |
| **Điểm đón** | **Tôi sẽ gửi sau**, các điểm có sẵn, hoặc **Khác (khách sạn / địa chỉ)**. |
| **Dịch vụ thêm (tuỳ chọn)** | Ô tích kèm giá. |
| **Thanh toán** | Chỉ hiện khi có hơn một cách trả. Xem [Tuỳ chọn thanh toán thêm](dat-dich-vu-tour-thanh-toan-them). |

Ở cuối form có phần tổng tiền: từng dòng, **Tổng cộng** và **Trả trước**.

## Hai cách đơn đi về đâu

::: tabs hinh-thuc
@tab Site có WooCommerce
Bấm nút **Đặt tour ngay**, tour vào giỏ hàng WooCommerce và khách được chuyển tới trang thanh toán. Trên trang thanh toán WooCommerce, các ô được gọn lại: ô địa chỉ thành **Khách sạn / địa chỉ** (không bắt buộc), thêm ô **WhatsApp / Zalo**, và ô ghi chú đơn thành **Yêu cầu đặc biệt**. Nút đặt hàng ghi **Xác nhận đặt tour**. Mỗi đơn chỉ có một tour: tour mới thay tour cũ trong giỏ, sản phẩm khác khách đã chọn vẫn giữ.

Đơn hiện ở **Lịch đặt tour** và trong danh sách đơn WooCommerce. Xem [Lịch đặt tour](dat-dich-vu-tour-lich).

@tab Site không có WooCommerce
Form hỏi thêm **Họ và tên**, **Điện thoại / Zalo**, **Email** và **Ghi chú**. Nút ghi **Đặt và thanh toán** khi Blueky Lite đang bật, ngược lại ghi **Gửi yêu cầu đặt tour**. Đơn lưu thành đơn đặt chỗ, quản lý ở màn đặt chỗ của nhóm **Bán hàng**; khách trả cọc hoặc trả đủ bằng QR qua Blueky Lite. Blueky Lite chưa bật thì đơn là yêu cầu chờ xác nhận.

Giữ chỗ chờ thanh toán mặc định 60 phút. Xem [Đơn đặt bàn và lịch hẹn](dat-dich-vu-don-ban-lich) và [Cách thu tiền và điều kiện](dat-dich-vu-thanh-toan).
:::

Bạn đổi được chữ trên nút ở ô **Chữ trên nút đặt** của tour. Sau khi gửi, form hiện thông báo trên trang tour: **Đã nhận thanh toán. Tour của bạn đã được xác nhận…** hoặc **Cảm ơn bạn! Chúng tôi đã nhận yêu cầu đặt tour…**.

## Bảo vệ và giới hạn

- Tour chỉ vào giỏ qua form đặt tour. Thêm bằng đường khác (link `?add-to-cart=`, plugin khác) thì hệ thống gỡ ra và nhắc khách chọn ngày.
- Mỗi chuyến giới hạn chỗ được kiểm lại lúc tạo đơn; hai khách bấm cùng lúc không lấy chung chỗ cuối. Khi tour hết chỗ, form báo và ngày đó ngừng nhận đặt.
- Site không có WooCommerce cũng có giới hạn như form đặt bàn: mỗi IP tối đa 6 lần mỗi giờ, mỗi IP, email hoặc số điện thoại tối đa 3 đơn đang chờ, mỗi email tối đa 6 đơn mỗi giờ, cả site tối đa 300 đơn công khai mỗi ngày. Người quản trị không bị giới hạn.
- Giỏ để lâu mà ngày đã qua, hoặc bảng giá và giờ đã đổi, thì tour bị gỡ và khách được nhắc đặt lại.
- Form giữ chạy tốt khi trang bị cache: mã bảo mật lấy mới khi khách bắt đầu điền.

Gặp thông báo lạ, xem [Xử lý lỗi đặt chỗ](dat-dich-vu-su-co).
