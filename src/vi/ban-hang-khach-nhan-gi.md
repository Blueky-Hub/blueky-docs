---
title: Khách thấy và nhận gì khi thanh toán
nav_title: Khách nhận được gì
description: Trang thanh toán có mã VietQR, trang quản lý thuê bao của khách và các email Bán hàng gửi đi, khi nào mỗi email được gửi và cách tắt chúng.
---

Khách không vào trang quản trị. Họ nhận link, mở trang thanh toán, quét mã và nhận email. Trang này mô tả đúng những gì khách thấy để bạn biết nói gì khi họ hỏi.

## Trang thanh toán

Link thanh toán có dạng `/?bk_pay=<số>&k=<khoá>` và chỉ ai có link mới mở được (khoá nằm trong link). Trang này không được công cụ tìm kiếm lập chỉ mục. Bạn lấy link ở **Sao chép link** trong chi tiết khoản.

Khoản chờ thanh toán hiện:

- Mã khoản, nội dung, tên khách, số tiền và trạng thái.
- Mã QR dưới dòng **Quét bằng ứng dụng ngân hàng bất kỳ**. Mã VietQR được dựng ngay trên site, không tải ảnh từ dịch vụ ngoài.
- Thông tin để chuyển tay: **Ngân hàng**, **Số tài khoản**, **Chủ tài khoản**, **Số tiền** (hoặc **Số tiền còn thiếu** nếu đã trả một phần), **Nội dung chuyển khoản**, mỗi mục có nút **Sao chép**.
- Lời nhắc giữ đúng nội dung chuyển khoản để thanh toán được xác nhận tự động.

Trang tự hỏi site mỗi 5 giây trong 2 phút đầu rồi mỗi 15 giây (dừng sau khoảng 30 phút, tải lại trang thì hỏi tiếp) và tải lại khi khoản đổi trạng thái. Chuyển khoản đôi khi mất vài phút; nếu chưa thấy tiền, trang nhắc khách giữ biên lai và liên hệ bạn kèm nội dung chuyển khoản.

Các trạng thái khác: khoản đã trả hiện "Đã nhận thanh toán. Cảm ơn bạn." và nút **Tiếp tục** nếu bạn đặt **Sau khi trả xong, mở**; khoản đã huỷ hiện lời báo và đề nghị liên hệ bạn; chưa bật SePay thì hiện "Hiện chưa nhận thanh toán online. Liên hệ với chúng tôi.".

::: note Khoản thử
Khoản tạo ở chế độ thử không có mã QR. Quản trị viên đã đăng nhập thấy nút **Giả lập trả** và **Giả lập trả một nửa**; người khác chỉ thấy ghi chú rằng chỉ quản trị viên mới giả lập được.
:::

## Trang quản lý thuê bao

Mỗi thuê bao có link riêng (`/?bk_sub=<số>&k=<khoá>`, bạn lấy ở **Link cho khách** trong chi tiết thuê bao). Khách thấy trạng thái, giá, ngày hết hạn hoặc **Kỳ kế tiếp đến hạn**, **Số kỳ đã trả**, nút **Thanh toán … ngay** khi có khoản đang chờ, **Lịch sử thanh toán**, và có thể bấm **Huỷ gia hạn** hoặc **Bật lại gia hạn**. Xem thêm [Quản lý thuê bao](ban-hang-thue-bao).

## Email gửi đi

Email gửi bằng chức năng gửi thư của WordPress, tiêu đề có dạng "Tên site – tiêu đề"; khoản thử có thêm "[THỬ]" ở đầu. Email cho khách chỉ gửi khi bật **Email cho khách** ở [Cài đặt Bán hàng](ban-hang-cai-dat).

| Email | Tiêu đề | Khi nào gửi |
|---|---|---|
| Yêu cầu thanh toán | Yêu cầu thanh toán | Khi tạo yêu cầu có chọn gửi, hoặc bấm **Gửi lại link qua email** |
| Biên nhận | Đã nhận thanh toán | Khi khoản nhận đủ tiền |
| Thuê bao mới | Thuê bao của bạn | Vừa đăng ký, kèm link trả kỳ đầu |
| Bắt đầu dùng thử | Bắt đầu dùng thử | Khi thuê bao vào thời gian dùng thử |
| Gia hạn | Thanh toán gia hạn | Khi khoản kỳ tới được tạo, trước hạn theo **Báo trước hạn** |
| Đến hạn | Hôm nay đến hạn thanh toán | Ngày thuê bao đến hạn, khi chuyển sang **Quá hạn** |
| Tạm khoá | Thuê bao tạm khoá | Khi hết ân hạn |
| Kết thúc | Thuê bao đã kết thúc | Khi thuê bao kết thúc |
| Báo chủ site | Đã nhận thanh toán | Khi tiền về, gửi tới các địa chỉ ở **Báo khi tiền về**, kèm link mở khoản trong Blueky |

Email thuê bao đều có link **Quản lý thuê bao** và nút **Thanh toán ngay** khi có khoản đang chờ. Nếu bạn chọn **FunnelKit Automations gửi** cho **Email thuê bao**, Blueky Lite không gửi các email thuê bao nữa (biên nhận vẫn do Blueky Lite gửi).

::: caution Khách tự đăng ký trên site
Khi khách chưa đăng nhập tự mua hoặc đăng ký bằng form trên trang, site không gửi email đòi tiền hay bắt đầu dùng thử tới địa chỉ họ vừa gõ (tránh bị lợi dụng để gửi thư cho người khác). Khách được chuyển thẳng tới trang thanh toán hoặc trang thuê bao. Biên nhận sau khi tiền về vẫn được gửi.
:::

## Bước tiếp theo

Muốn đặt form mua hoặc đăng ký lên trang, xem [Sản phẩm và mã nhúng](ban-hang-san-pham). Muốn xử lý một khoản khách hỏi, mở nó ở [Quản lý khoản thanh toán](ban-hang-thanh-toan).
