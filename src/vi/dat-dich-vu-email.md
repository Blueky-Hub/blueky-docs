---
title: Email Blueky Booking gửi đi khi nào và tới ai
nav_title: Email gửi đi
description: Danh sách email khách và quản trị nhận khi có đơn mới, xác nhận, huỷ, báo giá, hoá đơn, nhắc ngày đi tour, cùng chỗ nhập địa chỉ nhận thông báo.
---

Blueky Booking gửi email cho khách và cho bạn ở các bước quan trọng của một đơn. Bảng dưới cho biết khi nào mỗi email được gửi, gửi cho ai và chỉnh ở đâu. Email gửi bằng chức năng gửi thư của WordPress, nên site cần cài đặt gửi email (SMTP) hoạt động.

## Email gửi cho khách

| Email (tiêu đề) | Khi nào gửi |
|---|---|
| **[Tên site] Đã nhận yêu cầu {đặt bàn, đặt tour hoặc lịch hẹn}** | Khách gửi form và đơn ở trạng thái **Chờ xác nhận** |
| **[Tên site] Thanh toán để giữ {…}** | Đơn đang giữ chỗ và chờ khách trả trước; thư kèm link thanh toán ở dòng riêng |
| **[Tên site] Đã xác nhận {…}** | Bạn bấm **Xác nhận**, hoặc đơn tự xác nhận hay đã trả đủ |
| **[Tên site] Yêu cầu {…} đã bị huỷ** | Bạn bấm **Huỷ** |
| **Báo giá hoặc Hoá đơn {số phiếu} – {tên site}** | Bạn bấm **Lưu và gửi email cho khách hàng** |

Cuối tiêu đề các email đặt chỗ có ngày giờ đặt, để khách có nhiều đơn phân biệt được. Nội dung có đoạn tóm tắt: nhà hàng hoặc dịch vụ, ngày giờ, số khách, hình thức, chủ đề, họ tên, liên hệ, ghi chú và khoản trả trước.

Email báo giá hoặc hoá đơn viết theo **Ngôn ngữ phiếu** bạn chọn, có ngày đi tour, điểm đón, múi giờ, thời hạn hiệu lực, nút **Xem báo giá** hoặc **Xem và thanh toán**, và link dự phòng dạng chữ khi nút không bấm được.

## Email gửi cho bạn

| Email | Khi nào gửi | Gửi tới |
|---|---|---|
| **Đặt bàn mới**, **Đặt tour mới**, **Lịch hẹn mới** | Có đơn mới | **Email nhận thông báo** của bài nhà hàng hoặc dịch vụ; trống thì email quản trị site |
| **Báo giá/hoá đơn {số}: khách hàng đã chấp nhận hoặc thanh toán** | Khách chấp nhận báo giá hoặc trả tiền | Email quản trị site, nếu bật **Báo khi khách hàng chấp nhận / thanh toán** |
| **{N} tour sắp khởi hành** | Mỗi sáng, có hoá đơn có ngày đi trong số ngày đã đặt | Email quản trị site; đặt số ngày ở **Nhắc trước ngày đi tour** |

Email đơn mới có tên và email khách ở **Reply-To**, nên bạn trả lời thẳng cho khách. Thư chứa tóm tắt đơn, trạng thái và link tới màn đặt chỗ.

## Chỉnh ở đâu

| Việc | Chỗ chỉnh |
|---|---|
| Địa chỉ nhận email đơn mới | Ô **Email nhận thông báo** trên bài nhà hàng hoặc dịch vụ. Xem [Nhà hàng: giờ mở cửa, sức chứa và đặt bàn](dat-dich-vu-nha-hang) |
| Đơn tự xác nhận hay chờ bạn | Ô **Tự xác nhận** trên cùng bài |
| Email báo chấp nhận hoặc thanh toán, nhắc ngày đi | Tab **Cài đặt** của màn Báo giá. Xem [Cài đặt báo giá và hoá đơn](dat-dich-vu-bao-gia-cai-dat) |

Chỉ **Xác nhận** và **Huỷ** trên màn đặt chỗ gửi email cho khách; đổi sang **Hoàn tất**, **Không đến** hoặc **Về chờ xác nhận** thì không. Đơn tự huỷ vì quá hạn trả trước cũng không gửi email cho khách.

Với đặt tour qua WooCommerce, khách còn nhận các email đơn hàng thông thường của WooCommerce; Blueky Booking không đổi chúng ngoài việc thêm dòng **Gọi món** vào email đơn gọi món.

Xem thêm [Đơn đặt bàn, lịch hẹn](dat-dich-vu-don-ban-lich) và [Xử lý lỗi đặt chỗ](dat-dich-vu-su-co) nếu thư không tới.

Thư lạ gửi tới địa chỉ không phải của khách: xem [Email: ai gửi thư gì](email-tong-quan).
