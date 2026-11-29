---
title: Kết nối SePay để nhận tiền
nav_title: Kết nối SePay
description: Kết nối SePay bằng một nút hoặc nhập tay ngân hàng, số tài khoản và webhook, chọn tài khoản nhận tiền và bật chuyển khoản QR cho site.
---

Để site nhận tiền tự động, bạn cần nối nó với SePay: SePay báo về site mỗi khi tiền vào tài khoản ngân hàng của bạn. Phần này nằm ở tab **Cài đặt** (Blueky → Bán hàng → Thanh toán), khung **SePay**, có nhãn **Đang bật** hoặc **Chưa bật**.

## Cách dùng

::: steps
@step Kết nối SePay
Bấm **Kết nối SePay**, hoặc nhập tay **Ngân hàng**, **Số tài khoản**, **Chủ tài khoản**.

@step Chọn tài khoản nhận
Sau khi kết nối, chọn tài khoản ngân hàng nhận tiền ở ô **Tài khoản nhận**.

@step Bật chuyển khoản QR
Đánh dấu **Bật** (**Nhận chuyển khoản QR**) để khách thấy mã QR khi thanh toán.

@step Chạy thử an toàn
**Chế độ thử** không thu tiền thật. Tắt trước khi nhận khách thật.

@step Email rồi Lưu
Chọn email cho khách và người nhận báo khi tiền về, rồi bấm **Lưu**.
:::

## Cách 1: kết nối nhanh

Nút **Kết nối SePay** đưa bạn sang SePay để đăng nhập và cho phép truy cập. Xong, site tự lấy ngân hàng, số tài khoản, chủ tài khoản và tạo webhook, bạn không phải sao chép URL hay khoá.

Nút này chỉ hiện khi site đã có Mã bản quyền (License Key) của Blueky và máy chủ Blueky sẵn sàng cho kết nối nhanh. Chưa có, bạn dùng cách 2.

Sau khi kết nối, khung SePay hiện:

- **Tài khoản**: nhãn **Đã kết nối** và tên đăng nhập SePay, nút **Ngắt kết nối** (webhook đã tạo vẫn chạy).
- **Tài khoản nhận**: chọn tài khoản ngân hàng rồi bấm **Lưu**. Site điền ngân hàng, số tài khoản, chủ tài khoản, tạo (hoặc cập nhật) webhook "Có tiền vào" bảo mật HMAC-SHA256 và, nếu tiền tố mã dài 2 đến 3 chữ, thử thêm tiền tố vào cấu trúc mã thanh toán của SePay (bước này không bắt buộc).
- **Webhook**: "Đã tạo trên SePay", nút **Tạo khoá mới**.

Nếu SePay chưa có tài khoản ngân hàng nào, site báo đã kết nối nhưng chưa có tài khoản để chọn: liên kết ngân hàng ở my.sepay.vn rồi chọn lại.

## Cách 2: nhập tay

Điền các ô sau rồi **Lưu**:

| Ô | Nội dung |
|---|---|
| **Ngân hàng** | Chọn ngân hàng nhận tiền |
| **Số tài khoản** | Tài khoản đã liên kết SePay, hoặc tài khoản ảo (VA) của nó |
| **Chủ tài khoản** | Tên chủ tài khoản, ví dụ NGUYEN VAN A |
| **Webhook** | Địa chỉ webhook của site (chỉ đọc), dán vào my.sepay.vn → WebHooks |
| **Khoá bí mật** | Khoá bảo mật webhook, nút **Tạo khoá mới** |
| **Bật** | Đánh dấu **Nhận chuyển khoản QR** |

Mục **Cài đặt tay** ở cuối trang liệt kê 5 bước trên SePay:

::: steps
@step Tạo tài khoản
Ở my.sepay.vn: tạo tài khoản, liên kết ngân hàng.

@step Thêm tiền tố
Cấu hình công ty → Cấu trúc mã thanh toán: thêm tiền tố mã của site.

@step Thêm webhook
WebHooks → Thêm: sự kiện "Có tiền vào", JSON, URL webhook ở trên, bảo mật HMAC-SHA256 với khoá bí mật, bật gửi lại khi lỗi.

@step Điền và lưu
Điền ngân hàng, số tài khoản, chủ tài khoản trên site, đánh dấu **Bật**, rồi **Lưu**.

@step Gửi thử
Bấm "Gửi thử" ở SePay: tab **Giao dịch** có dòng mới là đã kết nối xong.
:::

## Khoá bí mật

Webhook xác thực bằng HMAC-SHA256 (chữ ký kèm mốc thời gian, lệch quá 300 giây bị từ chối) hoặc bằng API Key, dùng cùng một khoá. **Tạo khoá mới** làm khoá cũ hết hiệu lực ngay. Nếu đã kết nối nhanh, khoá mới được cập nhật lên SePay luôn; nếu nhập tay, bạn phải sửa khoá ở my.sepay.vn → WebHooks, nếu không thanh toán sẽ không được xác nhận.

## Khi có lỗi

| Cột Kết quả ở tab Giao dịch | Cách xử lý |
|---|---|
| **Sai khoá** hoặc **Sai khoá chữ ký** | Khoá ở SePay chưa đúng: sao chép lại khoá bí mật |
| **Lệch giờ máy chủ** | Giờ máy chủ của site bị sai: chỉnh giờ máy chủ |

Khi kết nối nhanh báo lỗi, site nói rõ: License Key không hợp lệ, thuộc site khác hoặc chưa gồm addon Blueky Lite, chưa cho phép truy cập SePay, phiên SePay hết hạn, hoặc tài khoản SePay thiếu quyền (cần quyền quản trị công ty).

## Bước tiếp theo

Kiểm tra kết nối ở [Xem giao dịch chuyển khoản](ban-hang-giao-dich). Chỉnh chế độ thử, tiền tố mã, email ở [Cài đặt Bán hàng](ban-hang-cai-dat). Rồi [tạo yêu cầu thanh toán](ban-hang-tao-yeu-cau) đầu tiên.
