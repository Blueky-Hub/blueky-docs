---
title: Xem giao dịch chuyển khoản
nav_title: Giao dịch chuyển khoản
description: Tab Giao dịch ghi lại 50 giao dịch SePay báo về site gần nhất và cho biết mỗi giao dịch khớp khoản nào, hoặc vì sao chưa khớp.
---

Tab **Giao dịch** (Blueky → Bán hàng → Thanh toán) là nhật ký tiền ngân hàng mà SePay báo về site: 50 giao dịch gần nhất. Khi tiền đã chuyển mà khoản thanh toán chưa đổi trạng thái, đây là nơi tìm lý do.

## Cách dùng

::: steps
@step Xem tiền về
Mỗi dòng là một giao dịch SePay báo về site, kèm **Thời gian**, **Số tiền** và **Nội dung chuyển khoản**.

@step Đối chiếu khoản
Bấm mã ở cột **Khoản** để mở khoản thanh toán đã khớp.

@step Xem cột Kết quả
"Không khớp khoản nào" nghĩa là nội dung chuyển khoản không có mã đúng.

@step Xử lý tiền chưa khớp
Mở khoản của khách đó và bấm **Đánh dấu đã thanh toán**.
:::

::: tip
Dòng **Webhook gần nhất** cho biết lần cuối SePay báo về và kết quả lần đó. Lâu không có dòng mới thì xem lại tab Cài đặt ([Kết nối SePay](ban-hang-ket-noi-sepay)).
:::

## Cột Kết quả nghĩa là gì

| Kết quả | Nghĩa |
|---|---|
| **Đủ tiền** | Khoản đã nhận đủ và chuyển sang Đã thanh toán |
| **Trả thiếu** | Đã nhận một phần, khoản còn thiếu |
| **Thừa tiền** | Khách chuyển nhiều hơn số cần trả, hoặc chuyển thêm cho khoản đã thanh toán |
| **Gửi trùng** | SePay gửi lại giao dịch đã tính rồi, không tính hai lần |
| **Đang bận, SePay sẽ gửi lại** | Khoản đang được xử lý ở lượt khác; site trả mã 503 để SePay gửi lại sau |
| **Tiền ra** | Giao dịch tiền ra khỏi tài khoản, bị bỏ qua |
| **Tài khoản khác** | Tiền về tài khoản không phải tài khoản đã cài đặt |
| **Không khớp khoản nào** | Nội dung chuyển khoản không có mã của khoản nào, hoặc có mã của hai khoản khác nhau (site không đoán khoản nào) |
| **Khoản đã huỷ** | Tiền về cho khoản đã huỷ: kiểm tra và hoàn lại tay nếu cần |
| **Không hợp lệ** | Giao dịch thiếu mã giao dịch hoặc số tiền không lớn hơn 0 |
| **Sai khoá** | Khoá ở SePay (API Key) chưa đúng |
| **Sai khoá chữ ký** | Khoá chữ ký ở SePay chưa đúng |
| **Lệch giờ máy chủ** | Giờ máy chủ của site lệch quá 300 giây so với SePay |

## Site khớp mã thế nào

Site tìm mã dạng tiền tố + số (ví dụ `ABCD123`) trong cả trường mã và nội dung chuyển khoản. Ngân hàng có thể chèn chữ trước hoặc sau, đổi sang chữ thường hay thêm dấu cách mà vẫn khớp. Site thử mọi tiền tố 2 đến 5 chữ, nên đổi **Tiền tố mã** ở Cài đặt thì khoản cũ vẫn khớp. Chỉ mã có thật trên site mới khớp.

Nếu khách sửa hay xoá nội dung chuyển khoản, giao dịch sẽ là "Không khớp khoản nào": mở khoản đúng và dùng **Đánh dấu đã thanh toán**.

## Bước tiếp theo

Mở khoản đã khớp ở [Quản lý khoản thanh toán](ban-hang-thanh-toan). Lỗi sai khoá hay lệch giờ: sửa ở [Kết nối SePay](ban-hang-ket-noi-sepay). Đổi tiền tố mã: [Cài đặt Bán hàng](ban-hang-cai-dat).
