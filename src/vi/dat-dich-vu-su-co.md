---
title: Xử lý lỗi đặt chỗ thường gặp
nav_title: Lỗi thường gặp
description: Gặp thông báo lỗi trên form đặt tour, đặt bàn, gọi món hay màn báo giá? Xem nguyên nhân thật của từng thông báo và các bước sửa theo từng trường hợp.
---

Trang này gom các thông báo mà khách hoặc bạn có thể gặp khi dùng Blueky Booking, mỗi thông báo kèm nguyên nhân và cách xử lý. Thông báo được ghi đúng chữ hiện trên màn hình.

## Form tour báo chưa có bảng giá

Thông báo (chỉ người quản trị thấy): **Blueky Tour Booking: sản phẩm chưa có bảng giá tour.** hoặc **bài tour chưa có bảng giá.**

**Nguyên nhân:** sản phẩm hoặc bài tour chưa có bảng giá tour riêng và giá ghép đoàn bằng 0.

1. Mở sản phẩm tour (site có WooCommerce) hoặc bài tour (site không có), tab **Giá** của hộp **Blueky Tour Booking**.
2. Nhập ít nhất một bậc **Tour riêng** hoặc **Ghép đoàn: giá / người lớn**.
3. Lưu và tải lại trang tour. Xem [Giá, ngày, điểm đón và dịch vụ thêm](dat-dich-vu-tour-gia).

## Khách thấy Phiên đã hết hạn

Thông báo: **Phiên đã hết hạn. Tải lại trang rồi thử lại.**

**Nguyên nhân:** mã bảo mật của form hết hạn, thường do khách để trang mở rất lâu. Khách tải lại trang và gửi lại. Nếu lỗi lặp lại với mọi khách, kiểm tra plugin cache có đang giữ trang tour quá lâu không; form đã tự lấy mã mới khi khách bắt đầu điền nên lỗi này hiếm.

## Ngày hết chỗ hoặc quá nhiều người đặt

Thông báo: **Ngày này đã kín chỗ. Chọn ngày khác.**, **Ngày này chỉ còn N chỗ.** hoặc **Đang có nhiều người đặt ngày này. Thử lại sau ít phút.**

**Nguyên nhân:** tour đã đủ khách theo **Chỗ mỗi chuyến**, hoặc hai người đang đặt cùng ngày một lúc. Khách chọn ngày khác hoặc thử lại sau ít phút. Nếu bạn muốn nhận thêm khách, tăng **Chỗ mỗi chuyến** ở tab **Ngày & số khách**.

## Khách gửi quá nhiều lần

Thông báo: **Bạn đã gửi quá nhiều lần. Thử lại sau hoặc liên hệ chúng tôi.** (tour) hoặc **… Thử lại sau hoặc gọi cho chúng tôi.** (đặt bàn, lịch hẹn)

**Nguyên nhân:** một IP gửi quá 6 lần mỗi giờ, một email gửi quá 6 đơn mỗi giờ, một IP, email, số điện thoại đã có 3 đơn đang chờ xác nhận, hoặc cả site đã nhận đủ 300 đơn công khai trong ngày. Xác nhận hoặc huỷ các đơn chờ ở [Đơn đặt bàn và lịch hẹn](dat-dich-vu-don-ban-lich), hoặc để khách thử lại sau.

## Giờ đặt bàn không còn

Thông báo: **Khung giờ này đã kín chỗ. Chọn giờ khác.** hoặc **Ngày giờ này không nhận đặt. Chọn ngày giờ khác.**

**Nguyên nhân:** khung giờ đã đủ **Sức chứa mỗi khung giờ**, hoặc ngày giờ khách chọn nằm ngoài giờ mở cửa, ngày nghỉ, hoặc quá sát giờ hiện tại theo **Đặt trước tối thiểu**. Khách chọn giờ khác; bạn kiểm tra các ô giờ ở [Nhà hàng](dat-dich-vu-nha-hang) hoặc [Dịch vụ tư vấn](dat-dich-vu-tu-van).

## Không mở được trang thanh toán

Thông báo: **Chưa mở được trang thanh toán. Liên hệ chúng tôi để được hỗ trợ.**

**Nguyên nhân:** form đã nhận đơn có trả trước nhưng Blueky Lite chưa tạo được khoản thanh toán; đơn bị huỷ. Kiểm tra Blueky Lite đang bật và đã có nhà cung cấp thanh toán, rồi cho khách đặt lại. Xem [Cách thu tiền và điều kiện](dat-dich-vu-thanh-toan).

## Thực đơn không hiện

Thông báo (người có quyền sửa bài thấy): **Blueky Booking: Gọi món đang tắt hoặc site chưa có WooCommerce.** hoặc **Chọn danh mục thực đơn cho nhà hàng này (ô "Thực đơn").**

**Cách xử lý:** bật WooCommerce, tích chức năng **Gọi món** trong [Cài đặt đặt chỗ](dat-dich-vu-loai-dat-cho), rồi mở bài nhà hàng và tích danh mục ở ô **Thực đơn (danh mục sản phẩm)**. Xem [Gọi món](dat-dich-vu-goi-mon).

## Form đặt bàn không hiện

Thông báo (người có quyền sửa bài thấy): **Blueky Booking: hãy chọn bài Nhà hàng hoặc Dịch vụ tư vấn đang bật.**

**Cách xử lý:** shortcode `[bk_reservation id="…"]` trỏ tới bài không phải nhà hàng hay dịch vụ tư vấn, hoặc loại đó đang tắt. Sửa `id`, hoặc bật loại trong Cài đặt đặt chỗ. Nhà hàng đã tắt **Đặt bàn** cũng không hiện form.

## Lịch đặt tour trống

Thông báo: **WooCommerce chưa bật nên không liệt kê được đơn tour.** Lịch trống lúc này không có nghĩa là chưa có đơn. Bật WooCommerce, hoặc xem đơn tour ở màn đặt chỗ nếu site không dùng WooCommerce. Xem [Lịch đặt tour](dat-dich-vu-tour-lich).

## Báo giá không gửi được

Thông báo: **Nhập email khách hàng trước.** (thiếu email) hoặc **Không gửi được email. Kiểm tra cài đặt gửi email (SMTP) của site.**

Điền email vào khối **Khách hàng**, hoặc cài đặt gửi thư của site. Nếu vẫn chưa gửi được, sao chép link ở khối **Link cho khách** và gửi qua Zalo hoặc WhatsApp, rồi bấm **Đánh dấu đã gửi**. Xem [Soạn báo giá và hoá đơn](dat-dich-vu-bao-gia-soan).

## Cần hỗ trợ thêm

Khi báo lỗi, ghi lại chữ thông báo, trang xảy ra lỗi, loại đặt chỗ, site có WooCommerce hay không và Blueky Lite đã bật chưa. Bắt đầu lại từ [Blueky Booking là gì và bắt đầu từ đâu](dat-dich-vu-tong-quan) nếu cần xem lại điều kiện.
