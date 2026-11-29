---
title: Tin nhắn từ Live chat đi đâu: phiếu, email và FluentCRM
nav_title: Nơi nhận tin nhắn
description: Khi khách để lại lời nhắn trong khung chat, tin đi thành phiếu hỗ trợ hoặc email cho bạn, và có thể lưu liên hệ vào FluentCRM kèm thẻ.
---

Khách để lại lời nhắn trong khung chat không đi vào hư không. Khách hàng đã đăng nhập thành phiếu hỗ trợ, người khác thành email cho bạn, và liên hệ có thể được lưu vào FluentCRM.

## Tin đi đâu

| Người gửi | Điều gì xảy ra |
|:---|:---|
| Khách hàng đã đăng nhập và được mở phiếu | Mở một [phiếu hỗ trợ](ho-tro-khach-hang-xu-ly-phieu) với chủ đề là dòng đầu của tin nhắn, kèm cuộc trò chuyện với trợ lý AI nếu có. Phiếu không cần chọn phòng ban |
| Người chưa đăng nhập, hoặc đăng nhập nhưng chưa đủ điều kiện mở phiếu | Gửi email **Tin nhắn mới từ Live chat** cho bạn, và lưu liên hệ nếu bạn bật |

Email tới địa chỉ ở ô **Gửi tin nhắn tới email**. Để trống thì gửi cho quản trị viên mặc định của hỗ trợ, và nếu không có nữa thì gửi email quản trị của site. Email đặt địa chỉ khách làm người nhận trả lời, nên bạn chỉ cần bấm Trả lời. Ghi chú cuối tin cho biết khách gửi từ trang nào.

## Lưu liên hệ vào FluentCRM

Mục **Gửi liên hệ về** (thẻ **Khung chat**) chọn nơi lưu mỗi liên hệ mới:

| Lựa chọn | Nghĩa |
|:---|:---|
| **Site này (FluentCRM)** | Cần cài FluentCRM trên site này |
| **Site khác: …** | FluentCRM của một site đã nối trong Blueky → Kết nối site, ví dụ site cộng đồng |
| **Chỉ email** | Tin chỉ tới email của bạn, không lưu liên hệ |

Ô **Mã thẻ** (mặc định `live-chat`) là thẻ gắn vào liên hệ; thẻ được tạo nếu chưa có. Mỗi tin nhắn thành một ghi chú tên **Live chat** trên liên hệ. Dòng trạng thái bên cạnh cho bạn biết tin đang gửi về đâu. Chưa có FluentCRM và chưa nối site nào thì thẻ hiện gợi ý **Kết nối site với site cộng đồng của bạn** hoặc cài FluentCRM.

::: note Ô nhận thư không chọn sẵn
Ô "Gửi cho tôi bài viết, quà và ưu đãi mới qua email" không bao giờ được tích sẵn. Khách tích thì liên hệ chỉ chuyển sang chờ xác nhận và nhận email xác nhận của FluentCRM, không bị đăng ký thẳng.
:::

## Chống thư rác

Form có ô bẫy ẩn, form mở dưới 2 giây bị bỏ, và khách chưa đăng nhập gửi tối đa 5 tin mỗi giờ mỗi IP. Khách thấy lỗi nhẹ nhàng như "Bạn cho chúng tôi biết tên nhé." hoặc "Bạn nhập email đúng để chúng tôi trả lời nhé."

## Bước tiếp theo

Xử lý phiếu được mở từ chat ở [xử lý phiếu hỗ trợ](ho-tro-khach-hang-xu-ly-phieu), và xem số liên hệ mới ở [số liệu](ho-tro-khach-hang-live-chat-so-lieu).
