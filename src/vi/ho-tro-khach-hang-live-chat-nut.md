---
title: Nút Live chat: biểu tượng, màu, vị trí và liên kết mở chat
nav_title: Nút chat
description: Chỉnh nút chat nổi: cách mở, biểu tượng, chữ, màu, hiệu ứng, vị trí, thiết bị, và dùng liên kết hoặc shortcode để mở chat từ nút khác.
---

Thẻ **Nút** quyết định nút chat trông thế nào, nằm ở đâu và bấm vào thì làm gì. Xem kết quả ngay ở ô xem trước bên phải, rồi bấm **Lưu**.

## Các tuỳ chọn

| Tuỳ chọn | Mặc định | Lựa chọn và ghi chú |
|:---|:---|:---|
| **Bấm nút thì** | **Mở thẳng kênh đầu** | **Mở thẳng kênh đầu**, **Hiện danh sách kênh**, **Mở khung chat** (xem [tổng quan](ho-tro-khach-hang-live-chat-tong-quan)) |
| **Biểu tượng** | Bong bóng chat | **Bong bóng chat**, **Tin nhắn**, **Đang gõ**, **Hỗ trợ**, **Câu hỏi**, **AI**, **Bot**. Chỉ hiện khi không ở chế độ mở thẳng kênh đầu |
| **Chữ trên nút** | Trống | Vài chữ cạnh biểu tượng, ví dụ "Chat với chúng tôi"; nút thành dạng viên thuốc. Trống là chỉ có biểu tượng |
| **Màu** | Màu site | Màu của nút và khung chat. Màu site là màu cổng hỗ trợ hoặc màu chính của Hồ sơ thương hiệu. Ở chế độ mở thẳng kênh đầu, nút giữ màu của ứng dụng trừ khi bạn chọn màu riêng |
| **Hiệu ứng** | **Nhịp thở** | **Không**, **Nhịp thở** (sóng nhẹ khi nút vừa hiện, nhịp thở 3 lần khi lời mời hiện), **Rung nhẹ** (rung nhẹ khi lời mời hiện). Tự tắt với khách đã chọn giảm chuyển động trên máy |
| **Vị trí** | Góc phải dưới | Góc trái dưới hoặc góc phải dưới |
| **Thiết bị** | Điện thoại và máy tính | Điện thoại và máy tính, chỉ điện thoại, chỉ máy tính |
| **Cách lề** | 24 / 24 px máy tính, 16 / 16 px điện thoại | Cách cạnh và cách đáy màn hình, từ 0 đến 200 px. Thanh home của điện thoại được cộng thêm tự động. Tăng cách đáy nếu nút che nút lên đầu trang |
| **Tiêu đề** | Trống | Đầu danh sách kênh và đầu khung chat. Ở khung chat, trống là tên site. Chữ có sẵn là "Liên hệ với chúng tôi" |
| **Nút nhỏ** | Trống | Chữ trên nút phụ cạnh nút chính, ví dụ "Hỏi nhanh". Trống là nút tròn. Ẩn khi ở chế độ khung chat |

## Mở chat từ nút hoặc liên kết khác

Mục **Đường dẫn mở chat** liệt kê bốn mã bấm để chép: `#chat`, `#chat-human`, `#chat-ai`, `#chat-form`. Đặt một mã làm địa chỉ của bất kỳ nút hoặc liên kết nào trên site là mở được chat. Ở chế độ khung chat, `#chat-human`, `#chat-ai` và `#chat-form` mở thẳng từng màn.

Cách khác:

- Shortcode trong bài viết: `[blueky_chat text="Nhắn cho mình" view="form"]`. `view` nhận `home`, `human`, `ai` hoặc `form`; `text` trống thì dùng "Chat với chúng tôi"; có thêm `class` để gắn CSS.
- Thuộc tính `data-bkc-open="form"` trên bất kỳ phần tử nào.
- Trong code, gọi `bkChat.open()` hoặc `bkChat.open('form')`.

::: note Chế độ mở thẳng kênh đầu
Chế độ này chỉ có nút chính nếu bạn chỉ có một kênh. Với nhiều kênh, nút nhỏ cạnh nút chính mở danh sách đầy đủ.
:::

## Bước tiếp theo

Thêm nội dung cho khung chat ở [khung chat](ho-tro-khach-hang-live-chat-khung-chat), hoặc đặt lời mời hiện cạnh nút ở [lời mời](ho-tro-khach-hang-live-chat-loi-moi).
