---
title: Form đặt bàn và lịch hẹn của khách
nav_title: Form cho khách
description: Xem khách điền gì trên form đặt bàn hoặc lịch tư vấn, cách form chỉ hiện giờ còn chỗ, giới hạn chống spam và cách đặt form bằng shortcode bk_reservation.
---

Form đặt bàn và lịch hẹn cho khách chọn ngày, giờ và để lại liên hệ. Form chỉ hiện những giờ còn chỗ, kiểm lại chỗ lần nữa lúc gửi, và nếu bạn bật trả trước thì chuyển khách tới trang quét QR để giữ chỗ.

## Form xuất hiện ở đâu

- Bài **Nhà hàng** và **Dịch vụ tư vấn** tự hiện form ở cột phải, dưới tiêu đề **Đặt bàn** hoặc **Đặt lịch tư vấn**. Trên điện thoại form xếp dưới nội dung.
- Muốn đặt form chỗ khác, dùng shortcode `[bk_reservation id="123"]`, trong đó `id` là ID của bài nhà hàng hoặc dịch vụ. Đặt shortcode trong nội dung bài thì form không tự hiện thêm lần nữa.
- Nhà hàng đã tắt chức năng **Đặt bàn** thì form ẩn.
- Người quản trị thấy dòng nhắc nếu chọn bài không phải nhà hàng hay dịch vụ đang bật; khách thì không thấy gì.

## Các ô khách điền

| Ô | Dùng cho | Ghi chú |
|---|---|---|
| **Hình thức tư vấn** | Lịch tư vấn | Bắt buộc, chọn trong các hình thức bạn bật |
| **Chủ đề** | Lịch tư vấn | Chỉ hiện khi bạn đã nhập chủ đề |
| **Ngày** | Cả hai | Bắt buộc. Từ hôm nay tới số ngày **Nhận đặt xa nhất** |
| **Giờ** | Cả hai | Bắt buộc. Chọn ngày trước, form mới liệt kê giờ còn chỗ; ngày không còn giờ báo **Ngày này không còn giờ trống** |
| **Người lớn**, **Trẻ em** | Đặt bàn | Số khách theo **Số khách tối đa mỗi lần đặt**; ô **Trẻ em** chỉ hiện khi bạn bật hỏi trẻ em |
| **Họ và tên**, **Số điện thoại**, **Email** | Cả hai | Bắt buộc |
| **Ghi chú** | Cả hai | Tối đa 500 ký tự, có bộ đếm |
| Ô tích đồng ý | Cả hai | Bắt buộc: đồng ý chính sách bảo mật và điều khoản. Có link tới trang chính sách nếu site đã chọn |

Nếu bạn nhập **Ghi chú phí** (lịch tư vấn) hoặc bật trả trước, một dòng thông tin hiện phía trên nút gửi, ví dụ số tiền trả trước và cách trả bằng QR.

## Sau khi khách gửi

::: steps
@step Kiểm tra
Form kiểm họ tên, số điện thoại, email, số khách, đồng ý chính sách và giờ còn chỗ. Giữ nguyên chữ khách đã gõ khi có lỗi.

@step Tạo đơn
Đơn ở trạng thái **Chờ xác nhận**. Nếu bạn bật **Tự xác nhận** và không cần trả trước, đơn **Đã xác nhận** ngay.

@step Trả trước (nếu có)
Khách được chuyển tới trang quét QR. Trả đủ thì đơn tự xác nhận. Quá hạn giữ chỗ mà chưa trả thì đơn tự huỷ và giờ được nhả.

@step Gửi email
Khách nhận email "Đã nhận yêu cầu…" (kèm link trả tiền nếu có) và bạn nhận email thông báo đơn mới. Xem [Email gửi đi](dat-dich-vu-email).
:::

Nút gửi mặc định ghi **Đặt và thanh toán** khi có trả trước, **Gửi yêu cầu đặt bàn** cho nhà hàng, **Đặt lịch tư vấn** cho lịch tư vấn. Bạn đổi ở ô **Chữ trên nút gửi**.

## Giới hạn chống spam

- Mỗi địa chỉ IP gửi tối đa 6 lần mỗi giờ.
- Mỗi IP, email hoặc số điện thoại chỉ có 3 đơn đang chờ xác nhận cho các ngày từ hôm nay trở đi. Đơn trả trước đã quá hạn giữ chỗ không tính.
- Mỗi địa chỉ email gửi tối đa 6 đơn mỗi giờ, nên đổi IP liên tục cũng không gửi hàng loạt được.
- Cả site nhận tối đa 300 đơn đặt bàn và lịch hẹn công khai mỗi ngày.
- Người quản trị không bị các giới hạn này.
- Một ô ẩn ghi **Để trống ô này** bắt robot: ai điền ô đó sẽ không tạo được đơn.
- Hai khách gửi cùng lúc cho cùng một ngày được xử lý lần lượt, nên không ai lấy trùng chỗ cuối.

Khách vượt giới hạn thấy **Bạn đã gửi quá nhiều lần. Thử lại sau hoặc gọi cho chúng tôi.** Các thông báo khác ở [Xử lý lỗi đặt chỗ](dat-dich-vu-su-co).

Tiếp theo, quản lý đơn ở [Đơn đặt bàn và lịch hẹn](dat-dich-vu-don-ban-lich).
