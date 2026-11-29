---
title: Dịch vụ tư vấn: lịch làm việc và khung giờ hẹn
nav_title: Dịch vụ tư vấn
description: Tạo mỗi dịch vụ tư vấn một bài, đặt giờ làm việc, thời lượng buổi, hình thức gặp và chủ đề để khách đặt lịch hẹn không bị trùng giờ.
---

Mỗi dịch vụ tư vấn là một bài trong mục **Lịch tư vấn**. Bạn đặt giờ làm việc, thời lượng mỗi buổi và các hình thức gặp; form đặt lịch tự hiện cạnh nội dung bài và chỉ cho khách chọn những khung giờ còn trống, nên không có hai lịch trùng giờ.

## Mở danh sách Lịch tư vấn

Mục này nằm ở nhóm **Bán hàng** của thanh bên Blueky và chỉ hiện khi loại **Lịch tư vấn** đang bật trong [Cài đặt đặt chỗ](dat-dich-vu-loai-dat-cho). Tên loại bài là **Dịch vụ tư vấn**.

## Cách dùng

::: steps
@step Mỗi dịch vụ một bài
Nút thêm trên thanh trên tạo một dịch vụ tư vấn; form đặt lịch tự hiện.

@step Giờ làm việc và chủ đề
Đặt giờ làm việc, thời lượng mỗi buổi, hình thức gặp (online, văn phòng, điện thoại) và chủ đề cho khách chọn.

@step Xem lịch hẹn
Lịch hẹn mới nằm ở mục đặt chỗ trong nhóm **Bán hàng**. Xem [Đơn đặt bàn và lịch hẹn](dat-dich-vu-don-ban-lich).
:::

::: tip Bật tắt chức năng
Loại Lịch tư vấn không có chức năng con để bật tắt; bạn chỉ tích hoặc bỏ tích cả loại trong **Cài đặt đặt chỗ**.
:::

## Các ô nhập của bài tư vấn

Hộp **Blueky Booking: lịch tư vấn** chia thành bốn tab.

### Tab Lịch làm việc

| Ô | Ý nghĩa |
|---|---|
| **Giờ làm việc** | Mỗi dòng một khung. Mặc định `08:30-11:30` và `13:30-17:00`. |
| **Ngày làm việc** | Mặc định thứ Hai đến thứ Sáu. |
| **Thời lượng mỗi buổi (phút)** | Mặc định 60, tối thiểu 10. |
| **Nghỉ giữa hai buổi (phút)** | Mặc định 0. Khung hẹn kế tiếp bắt đầu sau thời lượng cộng thời gian nghỉ. |
| **Số lịch mỗi khung giờ** | 1 là một người tư vấn; 0 là không giới hạn. |
| **Đặt trước tối thiểu (giờ)** | Mặc định 24. |
| **Nhận đặt xa nhất (ngày)** | Mặc định 30, tối đa 730. |
| **Ngày nghỉ** | Mỗi dòng một ngày dạng năm-tháng-ngày. |

### Tab Form

| Ô | Ý nghĩa |
|---|---|
| **Hình thức** | **Online (gọi video)**, **Tại văn phòng**, **Qua điện thoại**. Mặc định hai hình thức đầu. Khách chọn một hình thức trên form. |
| **Chủ đề cho khách chọn** | Mỗi dòng một chủ đề. Trống thì form không hỏi chủ đề. |
| **Ghi chú phí** | Một dòng hiện dưới form, ví dụ "Miễn phí 30 phút đầu". |

### Tab Thông báo và tab Trả trước

Giống loại Nhà hàng: **Email nhận thông báo**, **Tự xác nhận**, **Chữ trên nút gửi**, **Số tiền trả trước (VND)**, **Giữ chỗ chờ thanh toán (phút)**. Riêng ô **Tính theo** của lịch tư vấn chỉ có **Mỗi lần đặt**. Bảng đầy đủ ở [Nhà hàng: giờ mở cửa, sức chứa và đặt bàn](dat-dich-vu-nha-hang).

## Khung giờ được tạo ra thế nào

Mỗi ngày làm việc, khung hẹn đầu tiên bắt đầu đúng giờ mở của mỗi dòng **Giờ làm việc**; các khung sau cách nhau bằng thời lượng cộng thời gian nghỉ, và khung cuối phải kết thúc trước giờ đóng. Với mặc định 60 phút, buổi sáng có các khung 08:30, 09:30 và 10:30. Khung quá sát giờ hiện tại (theo **Đặt trước tối thiểu**) hoặc ngày nghỉ sẽ không hiện cho khách.

Tiếp theo, xem khách điền gì ở [Form đặt bàn và lịch hẹn](dat-dich-vu-form-ban-lich).
