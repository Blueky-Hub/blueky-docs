---
title: Ai gửi email gì trên site Blueky
nav_title: Tổng quan
description: Nguồn nào của site gửi email gì (Booking, Hỗ trợ, Bán hàng, email tự động), bài nào đọc cho từng nguồn và cách chặn bot làm thư gửi tới địa chỉ lạ.
---

Một site Blueky gửi email từ nhiều nguồn, và mỗi nguồn có chỗ bật tắt riêng. Biết thư đến từ đâu là bước đầu tiên khi khách nhận thư lạ, nhận thư dồn hoặc không nhận được thư.

## Ai gửi email gì

| Nguồn | Gửi gì | Đọc ở |
|---|---|---|
| Blueky Booking | Đơn mới, xác nhận, huỷ, báo giá, hoá đơn, nhắc ngày đi tour | [Email Blueky Booking gửi đi](dat-dich-vu-email) |
| Hỗ trợ khách hàng | Phiếu mới, trả lời, đổi trạng thái, giao phiếu | [Email thông báo của phiếu hỗ trợ](ho-tro-khach-hang-email-thong-bao) |
| Bán hàng (Blueky Lite) | Link thanh toán, biên nhận, thư thuê bao | [Khách thấy và nhận gì khi thanh toán](ban-hang-khach-nhan-gi) |
| Blueky Tự động hoá | Email giỏ hàng bỏ rơi và các kịch bản bạn tự dựng | [Dùng AI và email tự động với Bán hàng](ban-hang-ai-funnelkit) |

Email giỏ hàng bỏ rơi do kịch bản của Blueky Tự động hoá gửi. Nếu bạn nhận loại thư này, hãy kiểm tra các kịch bản đang bật ở đó.

## Spam làm email gửi tới địa chỉ lạ

Bot có thể điền email rác vào form hoặc trang thanh toán, rồi email tự động gửi tới địa chỉ đó. Blueky đã chặn sẵn ở form đặt chỗ của nó:

| Chỗ | Chặn bằng | Giới hạn |
|---|---|---|
| Form đặt bàn và lịch tư vấn | Ô bẫy ẩn, mã nonce | 6 lần gửi mỗi giờ cho mỗi IP |
| Tính giá và báo giá tour | Giới hạn theo IP | 60 lượt mỗi phút cho mỗi IP; người sửa bài không bị giới hạn |

Trang thanh toán và giỏ hàng WooCommerce không do Blueky quản lý, nên các giới hạn trên không áp dụng ở đó. Cách chặn ở đó xem [Chặn bot spam làm email giỏ hàng bỏ rơi gửi tràn lan](email-chan-spam-gio-bo-do). Khách thật chạm giới hạn của form sẽ thấy thông báo gửi quá nhiều lần; cách xử lý ở [Xử lý lỗi đặt chỗ thường gặp](dat-dich-vu-su-co).

## Bước tiếp theo

- Khách không nhận được thư hoặc thư vào thư rác: [Email không tới khách hoặc vào thư rác](email-khong-toi-khach).
- Nhật ký thư đầy email lạ: [Chặn bot spam làm email giỏ hàng bỏ rơi gửi tràn lan](email-chan-spam-gio-bo-do).
