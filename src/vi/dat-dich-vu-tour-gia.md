---
title: Giá, ngày, điểm đón và dịch vụ thêm của tour
nav_title: Giá và dịch vụ thêm
description: Nhập bậc giá tour riêng, giá ghép đoàn, giá trẻ em, giới hạn khách, giờ khởi hành, điểm đón và dịch vụ thêm trong hộp Blueky Tour Booking.
---

Hộp **Blueky Tour Booking** chứa mọi thứ form đặt tour cần để tính tiền và nhận đơn. Hộp có các tab **Giá**, **Ngày & số khách**, **Điểm đón** và **Dịch vụ thêm**; thêm tab **Thanh toán thêm** khi bạn bật tuỳ chọn thanh toán.

## Hộp nằm ở đâu

- Site có WooCommerce: hộp nằm trong trang sửa **sản phẩm** tour. Sản phẩm là phần bán hàng, bài tour là phần nội dung.
- Site không có WooCommerce: hộp nằm ngay trên **bài tour**.

Một sản phẩm hay bài chỉ được coi là tour khi có bảng giá tour riêng hoặc giá ghép đoàn lớn hơn 0.

## Tab Giá

| Ô | Ý nghĩa |
|---|---|
| **Tour riêng: giá / người lớn theo số khách** | Mỗi dòng là "tới N khách thì giá mỗi người". Ví dụ 1 → 40, 5 → 35, 10 → 30. Để trống là không bán tour riêng. |
| **Ghép đoàn: giá / người lớn** | Giá khi khách đi cùng khách khác. Để trống là không có lựa chọn ghép đoàn. |
| **Trẻ em: giá / trẻ theo số trẻ** | Bậc giá cho trẻ em. Để trống thì dùng hệ số bên dưới. |
| **Hệ số giá trẻ em** | Giá trẻ em bằng hệ số nhân giá người lớn (mặc định 0,5; 0 là miễn phí). |
| **Ghi chú trẻ em** | Chữ gợi ý tuổi, ví dụ "Under 8 years old". |
| **Đặt cọc (%)** | 0 nghĩa là khách trả 100%. |

Khi có bảng giá trẻ em riêng, bậc giá tour riêng tính theo số người lớn; khi không có, tính theo tổng số khách. Không có ACF PRO thì bậc giá tour riêng là một ô viết `1:40|5:35|10:30` (số khách tối đa : giá).

## Tab Ngày & số khách

| Ô | Ý nghĩa |
|---|---|
| **Số khách tối đa mỗi đơn** | Mặc định 10. Tính cho một đơn đặt tour. |
| **Chỗ mỗi chuyến** | Tổng khách của mọi đơn cùng ngày (cùng giờ nếu tour có giờ khởi hành). Hết chỗ thì ngày đó không nhận đặt. Để trống là không giới hạn. |
| **Đặt trước tối thiểu (ngày)** | Mặc định 1. |
| **Giờ khởi hành (ghi chú)** | Chữ hiện dưới ô chọn ngày, ví dụ "Start 8:00 – 9:30 AM". |
| **Giờ khởi hành (người đặt chọn)** | Các giờ khách chọn khi đặt, ngăn bằng dấu phẩy, ví dụ `08:00, 13:30`. Để trống nếu không cần chọn giờ. |

Khách chỉ đặt được trong vòng hai năm kể từ hôm nay.

## Tab Điểm đón

| Ô | Ý nghĩa |
|---|---|
| **Hỏi điểm đón** | Bật (mặc định) thì form hỏi điểm đón. |
| **Điểm đón có sẵn** | Danh sách điểm khách chọn (cần ACF PRO). |
| **Cho chọn "Gửi sau"** | Khách được chọn gửi điểm đón sau (mặc định bật). |
| **Cho chọn "Khác" (tự nhập)** | Khách tự nhập khách sạn hoặc địa chỉ, tối đa 200 ký tự (mặc định bật). |

## Tab Dịch vụ thêm

Mỗi dịch vụ có **Tên**, **Giá** và **Tính theo**: **Mỗi đơn** hoặc **Mỗi người**. Khách tích chọn trên form ở mục **Dịch vụ thêm (tuỳ chọn)**. Không có ACF PRO thì mỗi dòng viết `Tên|giá|per_person` hoặc `Tên|giá|per_booking`.

Ô **Chữ trên nút đặt** ở cuối tab cho bạn đổi chữ trên nút gửi form.

::: note Mã giảm giá không áp cho dòng tour
Giá trong giỏ chỉ là số trả trước, nên mã giảm giá của WooCommerce không áp được cho dòng tour. Mỗi đơn tour luôn có số lượng 1.
:::

## Kiểm tra đã đúng chưa

Mở trang tour ở cửa sổ ẩn danh, chọn ngày và số khách. Phần **Bảng giá theo người** và dòng tổng tiền phải khớp với những gì bạn nhập. Nếu bạn là người quản trị mà form báo "sản phẩm chưa có bảng giá tour" hoặc "bài tour chưa có bảng giá", bảng giá còn trống: xem [Xử lý lỗi đặt chỗ](dat-dich-vu-su-co).

Tiếp theo, thêm cọc, giá theo mùa hoặc phụ thu ở [Tuỳ chọn thanh toán thêm](dat-dich-vu-tour-thanh-toan-them), hoặc xem khách đặt thế nào ở [Form đặt tour của khách](dat-dich-vu-tour-form).
