---
title: Tổng quan gửi email trên site Blueky
nav_title: Tổng quan
description: Đặt dịch vụ, Hỗ trợ, Bán hàng và Tự động hoá gửi email nào, tắt ở đâu, và bài nào đọc khi khách không nhận được thư hoặc thư tới người lạ.
---

Site Blueky gửi email ở nhiều chỗ: khách đặt tour nhận thư xác nhận, khách gửi phiếu hỗ trợ nhận thư trả lời, khách trả tiền nhận biên nhận, và kịch bản tự động gửi thư nhắc. Mỗi phần có công tắc riêng, nên khi một lá thư lạ xuất hiện, việc đầu tiên là biết nó đến từ phần nào.

## Site gửi email bằng cách nào

Blueky Booking, Blueky Support và Blueky Lite gửi email bằng chức năng gửi thư của WordPress. Thư tới được hộp thư của khách hay không phụ thuộc vào cách site gửi thư và vào bản ghi DNS của tên miền. Nếu khách báo không nhận được thư hoặc thư vào mục thư rác, xem [Email không tới khách hoặc vào thư rác](email-khong-toi-khach).

## Mỗi phần của Blueky gửi email gì

| Phần | Thư gửi khách | Thư gửi bạn | Bật, tắt hoặc chỉnh ở | Xem chi tiết |
|---|---|---|---|---|
| Đặt dịch vụ | Đã nhận yêu cầu, thanh toán để giữ chỗ, đã xác nhận, đã huỷ, báo giá hoặc hoá đơn | Đơn mới, khách chấp nhận hoặc trả tiền báo giá, nhắc tour sắp khởi hành | Ô **Email nhận thông báo** và **Tự xác nhận** trên bài nhà hàng, dịch vụ; tab **Cài đặt** của màn Báo giá | [Email Blueky Booking gửi đi](dat-dich-vu-email) |
| Hỗ trợ khách hàng | Đã nhận phiếu, có trả lời mới, đổi trạng thái, phiếu tự đóng | Phiếu mới, khách trả lời, được giao phiếu, tin nhắn mới từ Live chat | Thẻ **Email thông báo** trong cài đặt hỗ trợ (sáu công tắc, đều bật sẵn) | [Email thông báo của phiếu hỗ trợ](ho-tro-khach-hang-email-thong-bao) |
| Bán hàng | Yêu cầu thanh toán, biên nhận, các thư của thuê bao (mới, gia hạn, đến hạn, tạm khoá, kết thúc) | Đã nhận thanh toán | **Email cho khách** và **Báo khi tiền về** trong cài đặt Bán hàng | [Khách thấy và nhận gì khi thanh toán](ban-hang-khach-nhan-gi) |
| Tự động hoá | Email giỏ hàng bỏ rơi và các kịch bản bạn tự dựng | Không có | Từng kịch bản, chỉ chạy sau khi bạn bật | [Dùng AI và email tự động với Bán hàng](ban-hang-ai-funnelkit) |

Đơn hàng WooCommerce (ví dụ đặt tour qua WooCommerce) còn gửi các email đơn hàng thông thường của WooCommerce. Blueky không thay đổi chúng.

## Thư không như bạn mong đợi thì đọc bài nào

| Bạn thấy | Nguyên nhân thường gặp | Đọc |
|---|---|---|
| Khách không nhận được thư, hoặc thư vào thư rác | Site gửi thư chưa đáng tin cậy, thiếu bản ghi DNS xác thực | [Email không tới khách hoặc vào thư rác](email-khong-toi-khach) |
| Nhật ký thư đầy email giỏ hàng bỏ rơi gửi tới người lạ | Bot thêm hàng vào giỏ và điền email rác | [Chặn bot spam làm email giỏ hàng bỏ rơi gửi tràn lan](email-chan-spam-gio-bo-do) |
| Khách thật gặp thông báo gửi quá nhiều lần ở form đặt chỗ | Chạm giới hạn chống spam của form | [Xử lý lỗi đặt chỗ thường gặp](dat-dich-vu-su-co) |
| Không biết một lá thư do phần nào gửi | Đối chiếu tiêu đề thư với bảng trên | Các bài ở cột **Xem chi tiết** |

## Blueky chống spam ở những form nào

Blueky chặn sẵn ở các form của nó:

| Chỗ | Chặn bằng | Giới hạn |
|---|---|---|
| Form đặt bàn và lịch tư vấn | Ô bẫy ẩn, mã nonce | 6 lần gửi mỗi giờ cho mỗi IP |
| Tính giá và báo giá tour | Giới hạn theo IP | 60 lượt mỗi phút cho mỗi IP; người sửa bài không bị giới hạn |

Trang thanh toán và giỏ hàng WooCommerce không do Blueky quản lý, nên các giới hạn trên không áp dụng ở đó. Bot có thể thêm hàng vào giỏ và điền email rác để kích hoạt thư giỏ bỏ rơi; cách chặn ở [bài chặn bot spam](email-chan-spam-gio-bo-do).

## Đọc tiếp

- Thư không tới khách: [Email không tới khách hoặc vào thư rác](email-khong-toi-khach).
- Thư tới người lạ do bot: [Chặn bot spam làm email giỏ hàng bỏ rơi gửi tràn lan](email-chan-spam-gio-bo-do).
