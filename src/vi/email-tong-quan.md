---
title: Tổng quan Email: ai gửi thư gì và cách chặn spam
nav_title: Tổng quan
description: Nguồn nào của site gửi email gì (Booking, Hỗ trợ, Bán hàng, FunnelKit), bài nào đọc cho từng nguồn và cách chặn bot làm thư gửi tới địa chỉ lạ.
---

Một site Blueky gửi email từ nhiều nguồn, và mỗi nguồn có chỗ bật tắt riêng. Biết thư đến từ đâu là bước đầu tiên khi khách nhận thư lạ, nhận thư dồn hoặc không nhận được thư.

## Ai gửi email gì

| Nguồn | Gửi gì | Đọc ở |
|---|---|---|
| Blueky Booking | Đơn mới, xác nhận, huỷ, báo giá, hoá đơn, nhắc ngày đi tour | [Email Blueky Booking gửi đi](dat-dich-vu-email) |
| Hỗ trợ khách hàng | Phiếu mới, trả lời, đổi trạng thái, giao phiếu | [Email thông báo của phiếu hỗ trợ](ho-tro-khach-hang-email-thong-bao) |
| Bán hàng (Blueky Lite) | Link thanh toán, biên nhận, thư thuê bao | [Khách thấy và nhận gì khi thanh toán](ban-hang-khach-nhan-gi) |
| FunnelKit Automations | Email giỏ hàng bỏ dở và các kịch bản bạn tự dựng | [Dùng AI và FunnelKit với Bán hàng](ban-hang-ai-funnelkit) |

Blueky không gửi email giỏ hàng bỏ dở. Nếu bạn nhận loại thư này, nó do FunnelKit gửi.

## Spam làm email gửi tới địa chỉ lạ

Bot có thể điền email rác vào form hoặc trang thanh toán, rồi email tự động gửi tới địa chỉ đó. Blueky đã chặn sẵn ở form đặt chỗ của nó:

| Chỗ | Chặn bằng | Giới hạn |
|---|---|---|
| Form đặt bàn và lịch tư vấn | Ô bẫy ẩn, mã nonce | 6 lần gửi mỗi giờ cho mỗi IP |
| Tính giá và báo giá tour | Giới hạn theo IP | 60 lượt mỗi phút cho mỗi IP; người sửa bài không bị giới hạn |

Trang thanh toán và giỏ hàng WooCommerce không do Blueky quản lý, nên các giới hạn trên không áp dụng ở đó. Cách chặn ở đó xem [Chặn email giỏ hàng bỏ dở do bot spam](email-chan-spam-gio-bo-do). Khách thật chạm giới hạn của form sẽ thấy thông báo gửi quá nhiều lần; cách xử lý ở [Xử lý lỗi đặt chỗ thường gặp](dat-dich-vu-su-co).

## Bước tiếp theo

- Khách không nhận được thư hoặc thư vào thư rác: [Email không tới khách hoặc vào thư rác](email-khong-toi-khach).
- Thư tới dồn một lúc hoặc trễ: [Email gửi dồn và việc hẹn giờ WP-Cron](email-gui-don-wp-cron).
- Nhật ký thư đầy email lạ: [Chặn email giỏ hàng bỏ dở do bot spam](email-chan-spam-gio-bo-do).
