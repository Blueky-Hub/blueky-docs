---
title: Cài đặt báo giá và hoá đơn: thuế, cọc, số phiếu
nav_title: Cài đặt báo giá
description: Đặt mặc định thuế, tiền cọc, số ngày hiệu lực, tiền tố số phiếu, thông tin người bán, chân phiếu và email nhắc trước ngày đi tour cho báo giá và hoá đơn mới.
---

Tab **Cài đặt** của màn Báo giá giữ những giá trị mà mọi phiếu mới lấy làm mặc định. Bạn đặt một lần; từng phiếu vẫn sửa riêng được.

## Mở tab

Vào màn **Báo giá** rồi bấm tab **Cài đặt**. Xem [Báo giá và hoá đơn: danh sách](dat-dich-vu-bao-gia-danh-sach) nếu chưa biết màn này.

## Cách dùng

::: steps
@step Đặt mặc định
Thuế, tiền cọc, số ngày báo giá có hiệu lực và hạn trả hoá đơn.

@step Đặt số phiếu
Đặt tiền tố cho số báo giá và số hoá đơn.

@step Điền thông tin người bán
Tên công ty, địa chỉ, mã số thuế; ghi thông tin chuyển khoản ở chân phiếu.

@step Bật thông báo
Nhận email khi khách hàng chấp nhận, thanh toán và trước ngày đi tour.

@step Lưu cài đặt
Phiếu mới lấy theo các giá trị này; từng phiếu vẫn sửa được.
:::

## Các nhóm cài đặt

### Mặc định cho phiếu mới

| Ô | Mặc định | Ý nghĩa |
|---|---|---|
| **Thuế** | 0 | Phần trăm thuế, ví dụ 8 hoặc 10 cho VAT; 0 là không có dòng thuế. |
| **Đặt cọc** | 30 | Phần trăm đợt 1. Lớn hơn 0 thì phiếu mới chia 2 đợt. |
| **Báo giá có hiệu lực** | 7 ngày | Báo giá mới có **Hiệu lực đến** sau chừng này ngày. |
| **Hạn thanh toán hoá đơn** | 3 ngày | Hoá đơn mới có hạn thanh toán sau chừng này ngày. |

### Đánh số phiếu

| Ô | Mặc định | Ý nghĩa |
|---|---|---|
| **Tiền tố báo giá** | `BG-` (tiếng Anh `Q-`) | Tối đa 12 ký tự. Dưới ô có dòng **Số kế tiếp** cho biết số phiếu sẽ cấp, ví dụ `BG-0001`. |
| **Tiền tố hoá đơn** | `HD-` (tiếng Anh `INV-`) | Như trên. |

### In trên phiếu

| Ô | Ý nghĩa |
|---|---|
| **Thông tin người bán** | Đầu mỗi phiếu: tên công ty, địa chỉ, mã số thuế, điện thoại. Mặc định lấy tên site, địa chỉ cửa hàng WooCommerce và email. |
| **Chân phiếu** | Ví dụ thông tin chuyển khoản, điều khoản. |

### Thông báo

| Ô | Mặc định | Ý nghĩa |
|---|---|---|
| **Nhắc trước ngày đi tour** | 3 ngày trước | Mỗi sáng, hoá đơn sắp tới ngày đi trong khoảng này được gửi email nhắc tới email quản trị site. 0 là tắt, tối đa 60. |
| **Báo khi khách hàng chấp nhận / thanh toán** | Bật | Gửi email tới email quản trị khi khách chấp nhận hoặc thanh toán. |

Email nhắc gom các hoá đơn có ngày đi tour trong số ngày tới vào một thư, mỗi ngày một lần lúc 8:00 theo lịch chạy nền của WordPress; hoá đơn đã nhắc cho một ngày đi sẽ nhắc lại nếu bạn đổi ngày đi.

::: note Múi giờ của site
Nếu múi giờ của site chưa là một thành phố (ví dụ đang là "UTC+7"), tab hiện cảnh báo rằng phiếu mới dùng múi giờ mặc định của addon. Từng phiếu vẫn chọn được múi giờ khác. Muốn đổi mặc định, chọn thành phố nơi diễn ra tour ở **Cài đặt → Chung → Múi giờ** của WordPress.
:::

Bấm **Lưu cài đặt** để áp dụng. Xem thêm [Soạn báo giá và hoá đơn](dat-dich-vu-bao-gia-soan) và [Email gửi đi](dat-dich-vu-email).
