---
title: Cài đặt chung và thuê bao của Bán hàng
nav_title: Cài đặt chung
description: Các cài đặt chung của Bán hàng: chế độ thử, tiền tố mã, email cho khách, người nhận báo khi tiền về và thời hạn báo, ân hạn, tự kết thúc của thuê bao.
---

Ngoài khung SePay (xem [Kết nối SePay](ban-hang-ket-noi-sepay)), tab **Cài đặt** (Blueky → Bán hàng → Thanh toán) có hai khung: **Chung** và **Thuê bao**. Sửa xong bấm **Lưu**; site báo "Đã lưu cài đặt.".

## Khung Chung

| Cài đặt | Làm gì | Mặc định |
|---|---|---|
| **Chế độ thử** (**Không thu tiền thật**) | Khoản mới được đánh dấu **Thử** và không thu tiền thật. Trang thanh toán có nút "Giả lập trả" thay cho mã QR (chỉ quản trị viên đã đăng nhập thấy); đặt chỗ và email chạy như khi tiền về thật | Tắt |
| **Tiền tố mã** | 2 đến 5 chữ cái; nội dung chuyển khoản là tiền tố cộng số. Chỉ áp dụng cho khoản tạo mới | Site mới: 4 chữ ngẫu nhiên. Site đã có khoản từ trước: BK |
| **Email cho khách** (**Gửi link và biên nhận**) | Có gửi email link thanh toán và biên nhận cho khách không | Bật |
| **Báo khi tiền về** | Danh sách email nhận thông báo khi tiền về, cách nhau bằng dấu phẩy; để trống thì không gửi | Email quản trị của site |

::: caution Hai site cùng một tài khoản ngân hàng
Nếu site khác cũng nhận tiền về cùng tài khoản ngân hàng, mỗi site phải có **Tiền tố mã** riêng. Nếu không, chuyển khoản cho site này có thể khớp nhầm khoản cùng số ở site kia.
:::

Khi **Chế độ thử** đang bật, đầu mỗi trang Bán hàng có thông báo **Đang bật chế độ thử.** Nhớ tắt trước khi nhận khách thật.

## Khung Thuê bao

| Cài đặt | Làm gì | Mặc định |
|---|---|---|
| **Thu định kỳ** (**Thuê bao và gói**) | Tắt chỉ ẩn màn hình: tab Thuê bao và kiểu thu Định kỳ. Thuê bao đang có vẫn gia hạn bình thường | Bật |
| **Báo trước hạn** | Số ngày trước hạn để tạo khoản gia hạn và gửi email (0 đến 30) | 3 ngày |
| **Ân hạn** | Số ngày sau hạn khách vẫn dùng được khi chưa trả; sau đó tạm khoá (0 đến 60) | 3 ngày |
| **Tự kết thúc** | Số ngày sau hạn mà chưa trả thì kết thúc hẳn; cũng là thời gian chờ trả kỳ đầu (1 đến 365) | 14 ngày |
| **Email thuê bao** | **Blueky Lite gửi** hoặc **FunnelKit Automations gửi**. Chỉ hiện khi FunnelKit Automations đang chạy | Blueky Lite gửi |

**Tự kết thúc** không được nhỏ hơn **Ân hạn**: nếu bạn nhập số nhỏ hơn, site tự nâng lên bằng số ngày ân hạn. Chi tiết cách các số này chạy nằm ở [Quản lý thuê bao](ban-hang-thue-bao). Chọn FunnelKit gửi email thì xem [Dùng AI và FunnelKit](ban-hang-ai-funnelkit).

## Bước tiếp theo

Cài đặt xong, thử bằng [Tạo yêu cầu thanh toán](ban-hang-tao-yeu-cau) ở chế độ thử, rồi tắt chế độ thử. Xem email mà các cài đặt này điều khiển ở [Khách nhận gì](ban-hang-khach-nhan-gi).
