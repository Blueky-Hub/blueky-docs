---
title: Nhà hàng: giờ mở cửa, sức chứa và đặt bàn
nav_title: Nhà hàng
description: Tạo mỗi nhà hàng hoặc chi nhánh một bài, đặt giờ mở cửa, bước giờ, sức chứa và số khách tối đa để form đặt bàn chỉ hiện những giờ còn chỗ.
---

Mỗi nhà hàng hoặc chi nhánh là một bài trong mục **Nhà hàng**. Bạn nhập giờ mở cửa và sức chứa một lần, form đặt bàn tự hiện cạnh nội dung bài và chỉ cho khách chọn những giờ còn chỗ.

## Mở danh sách Nhà hàng

Mục **Nhà hàng** nằm ở nhóm **Bán hàng** của thanh bên Blueky, và chỉ hiện khi loại **Nhà hàng** đang bật trong [Cài đặt đặt chỗ](dat-dich-vu-loai-dat-cho). Mục **Đơn gọi món** là mục con của **Nhà hàng**. Khi site chỉ bật loại Nhà hàng, mục đặt bàn cũng gom vào đây với tên **Đặt bàn**.

## Cách dùng

::: steps
@step Mỗi nhà hàng một bài
Nút thêm trên thanh trên tạo một nhà hàng; form đặt bàn tự hiện.

@step Giờ mở cửa và sức chứa
Trong bài nhà hàng, đặt giờ mở cửa, ngày mở, ngày nghỉ và sức chứa mỗi khung giờ.

@step Xem đơn đặt bàn
Đơn đặt bàn mới nằm ở mục đặt chỗ trong nhóm **Bán hàng**. Xem [Đơn đặt bàn và lịch hẹn](dat-dich-vu-don-ban-lich).
:::

::: tip Bật tắt chức năng
Ở **Cài đặt đặt chỗ**, bạn bật tắt riêng **Đặt bàn** và **Gọi món**. Nhà hàng chỉ nhận gọi món thì tắt **Đặt bàn**: form đặt bàn sẽ ẩn.
:::

## Các ô nhập của bài nhà hàng

Hộp **Blueky Booking: đặt bàn** chia thành bốn tab.

### Tab Giờ nhận khách

| Ô | Ý nghĩa |
|---|---|
| **Giờ mở cửa** | Mỗi dòng một khung, ví dụ `10:00-14:00` và `17:00-22:00`. Mặc định `10:00-22:00`. Khung đặt cuối cùng là giờ đóng cửa trừ một **Bước giờ**. |
| **Ngày mở cửa** | Các thứ nhận khách, mặc định cả tuần. |
| **Bước giờ (phút)** | 15, 30 hoặc 60 (mặc định 30): khoảng cách giữa hai giờ khách chọn được. |
| **Đặt trước tối thiểu (giờ)** | Mặc định 2. |
| **Nhận đặt xa nhất (ngày)** | Mặc định 60, tối đa 730. |
| **Ngày nghỉ** | Mỗi dòng một ngày dạng năm-tháng-ngày, ví dụ `2027-01-28`. |

### Tab Khách

| Ô | Ý nghĩa |
|---|---|
| **Số khách tối đa mỗi lần đặt** | Mặc định 20. |
| **Sức chứa mỗi khung giờ (khách)** | 0 là không giới hạn. Khung đã đủ khách sẽ ẩn khỏi form. |
| **Hỏi số trẻ em** | Mặc định bật. |
| **Ghi chú tuổi trẻ em** | Mặc định "dưới 6 tuổi". |

### Tab Thông báo và tab Trả trước

Hai tab này giống nhau ở nhà hàng và dịch vụ tư vấn.

| Ô | Tab | Ý nghĩa |
|---|---|---|
| **Email nhận thông báo** | Thông báo | Có đơn mới thì gửi tới đây; nhiều email cách nhau dấu phẩy. Trống là email quản trị site. |
| **Tự xác nhận** | Thông báo | Bật: đơn còn chỗ được xác nhận ngay. Tắt (mặc định): đơn ở trạng thái **Chờ xác nhận** để bạn tự xác nhận. |
| **Chữ trên nút gửi** | Thông báo | Trống là chữ mặc định theo loại. |
| **Số tiền trả trước (VND)** | Trả trước | 0 là không cần trả trước. Lớn hơn 0: gửi form xong khách được chuyển tới trang quét QR, trả đủ thì đơn tự xác nhận. Cần Blueky Lite đang bật. |
| **Tính theo** | Trả trước | **Mỗi lần đặt**, hoặc **Mỗi khách (chỉ nhà hàng)**. |
| **Giữ chỗ chờ thanh toán (phút)** | Trả trước | Từ 5 đến 1440, mặc định 30. Quá hạn chưa trả thì đơn tự huỷ và khung giờ được nhả cho khách khác. |

Chi tiết cách thu tiền ở [Cách thu tiền và điều kiện](dat-dich-vu-thanh-toan).

## Thực đơn và gọi món

Hộp **Blueky Booking: gọi món** có thêm **Thực đơn**, **Hình thức nhận món** và **Ghi chú dưới giỏ hàng**; xem [Gọi món](dat-dich-vu-goi-mon).

Tiếp theo, xem khách điền gì ở [Form đặt bàn và lịch hẹn](dat-dich-vu-form-ban-lich).
