---
title: Dùng AI và FunnelKit với Bán hàng
nav_title: AI và FunnelKit
description: Danh sách ability MCP để trợ lý AI tạo và xử lý khoản thanh toán, sản phẩm, thuê bao; và sự kiện cùng merge tag để FunnelKit Automations gửi email thuê bao.
---

Bán hàng có hai cách tự động hoá: để trợ lý AI làm thao tác thay bạn qua MCP (kết nối AI), hoặc để FunnelKit Automations gửi email thuê bao.

## Ability MCP cho trợ lý AI

Khi site đã kết nối AI qua MCP, trợ lý thấy 11 ability của Blueky Lite. Tên và mô tả của chúng viết bằng tiếng Anh (dành cho AI). Chỉ tài khoản có quyền quản lý site (quyền `manage_options`) dùng được; thao tác không hoàn tác được với tiền hoặc quyền truy cập (ghi nhận tiền, huỷ, kết thúc thuê bao) được đánh dấu để ứng dụng AI hỏi bạn trước.

| Ability | Làm gì |
|---|---|
| **Blueky: Get Payment Gateway Settings** (`blueky-lite/get-settings`) | Xem SePay đã sẵn sàng chưa, chế độ thử, tiền tố mã, địa chỉ webhook (không trả khoá bí mật) |
| **Blueky: List Payments** (`blueky-lite/list-payments`) | Liệt kê khoản thanh toán, lọc theo trạng thái, nội dung, nguồn tạo |
| **Blueky: Get Payment** (`blueky-lite/get-payment`) | Một khoản kèm link thanh toán, số tiền, trạng thái và lịch sử |
| **Blueky: Create Payment Request** (`blueky-lite/create-payment`) | Tạo yêu cầu bằng VND và trả về link gửi khách |
| **Blueky: Update Payment** (`blueky-lite/update-payment`) | Đánh dấu đã thanh toán, huỷ, mở lại, gửi lại link, chạy lại việc sau thanh toán, giả lập trả (chỉ khoản thử) |
| **Blueky: List Products** (`blueky-lite/list-plans`) | Liệt kê sản phẩm bán một lần và gói định kỳ |
| **Blueky: Save Product** (`blueky-lite/save-plan`) | Tạo hoặc sửa sản phẩm |
| **Blueky: List Subscriptions** (`blueky-lite/list-subscriptions`) | Liệt kê thuê bao, lọc theo gói, người dùng, nguồn, trạng thái |
| **Blueky: Get Subscription** (`blueky-lite/get-subscription`) | Một thuê bao kèm link cho khách, giá, hạn, số kỳ đã trả và lịch sử |
| **Blueky: Create Subscription** (`blueky-lite/create-subscription`) | Tạo thuê bao theo gói hoặc tự nhập điều khoản |
| **Blueky: Update Subscription** (`blueky-lite/update-subscription`) | Huỷ gia hạn, bật lại, kết thúc ngay, đánh dấu kỳ đã trả, tạo khoản kỳ tới, gửi lại link, đổi hạn, chạy kiểm tra hạn |

Ví dụ lời nhờ: "Tạo yêu cầu thanh toán 500.000 đồng cho chị Lan, nội dung đặt cọc tour, rồi cho tôi link". Các ability chỉ có khi site chạy Abilities API của WordPress; trợ lý không thấy ability nào thì kiểm tra phần bật tắt ability trên site.

::: caution Kiểm tra trước khi để AI ghi nhận tiền
"Đánh dấu đã thanh toán" và "kết thúc thuê bao" làm thay đổi tiền và quyền truy cập thật. Hãy đọc kỹ điều AI định làm trước khi đồng ý.
:::

## FunnelKit Automations

Khi plugin FunnelKit Automations đang chạy, Blueky Lite thêm một nguồn sự kiện tên **Blueky Lite** (nhóm Blueky) vào trình dựng automation:

| Sự kiện | Chạy khi |
|---|---|
| **Thuê bao mới** | Có thuê bao mới (form đăng ký, tạo yêu cầu, báo giá) |
| **Sắp đến hạn gia hạn** | Khoản của kỳ tới được tạo, vài ngày trước hạn (theo **Báo trước hạn**) |
| **Đã thu một kỳ** | Mỗi lần thu được một kỳ, kể cả kỳ đầu |
| **Thuê bao đổi trạng thái** | Thuê bao chuyển sang trạng thái bạn chọn: quá hạn, tạm khoá, huỷ gia hạn, kết thúc… |

Trong email hay SMS của automation, dùng nhóm merge tag **Thuê bao Blueky**:

| Merge tag | Nội dung |
|---|---|
| `{{blueky_sub_title}}` | Tên thuê bao |
| `{{blueky_sub_price}}` | Giá mỗi kỳ |
| `{{blueky_sub_end}}` | Hạn / ngày đến hạn |
| `{{blueky_sub_status}}` | Trạng thái thuê bao |
| `{{blueky_sub_periods}}` | Số kỳ đã trả |
| `{{blueky_sub_pay_url}}` | Link thanh toán (QR) |
| `{{blueky_sub_pay_amount}}` | Số tiền cần trả |
| `{{blueky_sub_manage_url}}` | Link quản lý thuê bao |

Để FunnelKit gửi thay Blueky Lite, vào tab Cài đặt, khung **Thuê bao**, chọn **FunnelKit Automations gửi** ở **Email thuê bao**, rồi **Lưu**. Blueky Lite ngừng gửi email thuê bao (mới, gia hạn, đến hạn, tạm khoá, kết thúc); biên nhận thanh toán vẫn do Blueky Lite gửi. Danh sách email mặc định xem ở [Khách nhận gì](ban-hang-khach-nhan-gi).

## Bước tiếp theo

Tuỳ chọn **Email thuê bao** nằm ở [Cài đặt Bán hàng](ban-hang-cai-dat). Hiểu các trạng thái mà sự kiện bám theo ở [Quản lý thuê bao](ban-hang-thue-bao). Bị bot làm FunnelKit gửi email giỏ bỏ rơi tới địa chỉ rác thì xem [Chặn bot spam làm email giỏ hàng bỏ rơi gửi tràn lan](email-chan-spam-gio-bo-do).
