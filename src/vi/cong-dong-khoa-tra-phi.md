---
title: Bán khoá học trả phí bằng Mua ngay và QR
nav_title: Bán khoá học
description: Bán khoá học bằng mã QR VietQR qua Blueky Lite, đặt màn hình khoá, nhóm của khoá, nút Nâng cấp; tiền về là học viên tự vào khoá và nhóm.
---

Với **Khoá trả phí**, thành viên bấm **Mua ngay**, quét mã QR VietQR và khi tiền về đủ thì tự vào khoá học và nhóm thực hành, không cần bạn bấm. Thu tiền do Blueky Lite lo; trang này nói phần hiển thị và luật bán trong cộng đồng.

## Trước khi bắt đầu

::: note Điều kiện
Cần Blueky Lite (nhận tiền qua SePay), khoá học đã có trong FluentCommunity. Ghi nhận tiền và lịch sử mỗi khoản xem ở nhóm Bán hàng, xem [Tổng quan Bán hàng](ban-hang-tong-quan).
:::

## Cách dùng

::: steps
@step Bật hai khối
Vào **Blueky › Cộng đồng › Trải nghiệm**, tab **Người lạ & bán khoá**, cụm **Khoá trả phí**, bật **Mua ngay (Blueky Lite)** và **Khoá trả phí**. Ở **Nút Nâng cấp** điền **Chữ nút Nâng cấp**, **Link nút Nâng cấp** (trống thì không có nút) và **Nhóm có nút Nâng cấp** (slug nhóm miễn phí, cách nhau bằng dấu phẩy).

@step Khai báo khoá bán bằng QR
Ở **Gamify**, tab **Khoá trả phí**, mục **Bán bằng QR**, ô **Bán bằng QR (Blueky Lite)**: mỗi dòng `slug khoá | giá | thời hạn | ID nhóm thực hành | slug thẻ FluentCRM | lợi ích; lợi ích | chính sách hoàn tiền`. Cũng ở mục này, tick **Chỉ nhận Gmail** nếu muốn người chưa có tài khoản mua bằng Gmail để đăng nhập học bằng nút Google.

@step Dựng màn hình khoá
Ô **Màn hình khoá**: mỗi dòng `slug khoá | lời hứa | kết quả; kết quả | người dẫn | nút | ghi chú dưới nút | học thử`. Nút viết `qr` hoặc `Chữ > link`; học thử là `hop` hoặc link. Giá lấy từ Bán bằng QR hoặc Khoá học có ổ khoá.

@step Nối nhóm với khoá
**Nhóm của khoá**: mỗi dòng `slug nhóm | slug khoá`, người chưa vào nhóm thấy thẻ dẫn về khoá. **Trong nhóm có gì**: mỗi dòng một lợi ích, `{dan}` là tên người dẫn dắt.

@step Chỉnh hộp Nâng cấp và lưu
**Tiêu đề hộp Nâng cấp** (mặc định "Nâng cấp trong {tên cộng đồng}") và **Dòng phụ hộp Nâng cấp** hiện khi bấm nút Nâng cấp. Bấm **Lưu**.
:::

## Luồng mua

- Thành viên mua cho chính mình. Người chưa đăng nhập nhập họ tên và email.
- Một email chỉ có một khoản đang chờ cho mỗi khoá; bấm lại là mở lại khoản cũ. Người lạ tạo mã tối đa 5 lần mỗi giờ mỗi địa chỉ IP.
- Tiền về đủ: addon tìm tài khoản theo email (chưa có thì tạo), thêm vào khoá và nhóm thực hành, gắn thẻ FluentCRM. Mọi bước ghi vào lịch sử khoản thanh toán ở Blueky Lite.
- Quản trị viên thử trọn luồng với khoản 2.000 ₫.
- Giá không âm: giá bằng hoặc nhỏ hơn 0 không tự mở khoá học. Mở khoá cần trả đủ theo giá hiện tại.
- Hết hạn thuê bao không gỡ học viên khỏi không gian của khoá họ đã mua.

Màn hình khoá có giá và nút, **Học thử** ngay tại chỗ, thẻ nhóm của khoá và dòng "Hoặc mở miễn phí ở Cấp N" nếu bạn đặt cấp ở [Gamify và cấp độ](cong-dong-cap-do).

## Bước tiếp theo

Muốn cấp quyền theo thuê bao thì xem [Gói thuê bao mở space](cong-dong-goi-thue-bao); muốn mở theo nhóm khách thì dùng [Thẻ thành viên](cong-dong-the-thanh-vien).
