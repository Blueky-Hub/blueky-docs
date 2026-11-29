---
title: Live chat là gì và cách bật nút chat trên site
nav_title: Tổng quan
description: Live chat là nút nổi đưa khách truy cập sang WhatsApp, Messenger, Zalo hoặc khung chat có trợ lý AI. Xem 3 chế độ và cách bật trong 4 bước.
---

Live chat là một nút nổi ở góc màn hình, đưa khách truy cập sang kênh nhắn tin quen thuộc như WhatsApp, Messenger, Zalo, Telegram… chỉ một chạm. Live chat không có máy chủ chat riêng: nút mở thẳng ứng dụng của kênh bạn chọn, hoặc mở một khung chat gọn có trợ lý AI và form để lại lời nhắn.

## Cách hoạt động

Mở Blueky → Cài đặt → **Cài đặt hỗ trợ**, thẻ **Live chat**. Phần đầu thẻ có công tắc **Đang hiện** / **Đang tắt**; Live chat mặc định **tắt**, cập nhật addon không tự bật nút trên site đang chạy. Bên trái là các thẻ nhỏ, bên phải là bản xem trước.

| Thẻ nhỏ | Làm gì | Trang |
|:---|:---|:---|
| **Kênh** | Chọn kênh khách có thể nhắn | [Kênh](ho-tro-khach-hang-live-chat-kenh) |
| **Nút** | Hình dạng, màu, vị trí của nút và cách mở | [Nút](ho-tro-khach-hang-live-chat-nut) |
| **Khung chat** | Lời chào, các thẻ nhắn tin, hỏi AI, lời nhắn (chỉ hiện ở chế độ **Mở khung chat**) | [Khung chat](ho-tro-khach-hang-live-chat-khung-chat) |
| **Lời mời** | Thẻ nhận quà, bong bóng mời, thẻ cộng đồng | [Lời mời](ho-tro-khach-hang-live-chat-loi-moi) |
| **Hiển thị** | Hiện ở trang nào, cho ai | [Hiển thị](ho-tro-khach-hang-live-chat-hien-thi) |
| **Số liệu** | Đếm lượt mở, bấm, liên hệ | [Số liệu](ho-tro-khach-hang-live-chat-so-lieu) |

Thanh ngôn ngữ phía trên các thẻ cho phép mỗi ngôn ngữ có bộ cài đặt riêng, xem [Live chat đa ngôn ngữ](ho-tro-khach-hang-live-chat-ngon-ngu).

## Ba chế độ của nút

Mục **Bấm nút thì** ở thẻ **Nút** chọn một trong ba:

- **Mở thẳng kênh đầu**: bấm là sang thẳng kênh đầu tiên. Nút nhỏ bên cạnh mở danh sách các kênh.
- **Hiện danh sách kênh**: bấm là hiện bảng chọn mọi kênh. Trên điện thoại là bảng trượt từ đáy, trên máy tính là thẻ nổi trên nút.
- **Mở khung chat**: một khung chat có ba lựa chọn, **Nhắn qua ứng dụng**, **Hỏi trợ lý AI** và **Để lại lời nhắn**.

## Bắt đầu trong 4 bước

Thẻ **Live chat** có khung **Bắt đầu trong 4 bước** (bấm **Tiếp** để qua bước, **Ẩn** để tắt khung):

::: steps
@step Chọn kênh
Giữ 1 đến 2 kênh bạn trả lời nhanh nhất. Một kênh thì khách truy cập bấm là tới.

@step Viết lời chào
Một câu chào như bạn nói, và một câu hỏi mở.

@step Bật quà
Có quà miễn phí thì bật **Thẻ nhận quà**, lối vào cho người chưa muốn mua.

@step Xem như người lạ
Xem trên điện thoại như khách truy cập mới, thấy ổn thì bật công tắc và bấm **Lưu**.
:::

::: tip Bản xem trước
Ô xem trước có nút chọn **Điện thoại** hoặc **Máy tính**, **Nút** hoặc **Bảng chọn**, và (khi site có thành viên) **Khách truy cập** hoặc **Đã đăng nhập**. Khi công tắc đang tắt, ô xem trước ghi "Khách truy cập chưa thấy nút".
:::

## Những điều nên biết

- Tối đa 10 kênh.
- Lần đầu chưa lưu, kênh WhatsApp lấy số điện thoại trong Hồ sơ thương hiệu, kèm kênh cổng hỗ trợ.
- Lưu cài đặt xoá cache trang để khách chưa đăng nhập thấy nút mới ngay.
- Mỗi lần khách bấm kênh, trang đẩy sự kiện `bk_chat_click` vào `dataLayer` (cho GTM, GA4) và phát sự kiện `bk:chat`.
- Ở đầu thẻ có liên kết **Nhật ký thay đổi** và **Chép thông tin báo lỗi** (địa chỉ site, phiên bản WordPress, theme, addon Blueky, trình duyệt) để dán vào tin báo lỗi.

## Bước tiếp theo

Bắt đầu với [kênh nhắn tin](ho-tro-khach-hang-live-chat-kenh), rồi chỉnh [nút chat](ho-tro-khach-hang-live-chat-nut). Muốn khách để lại lời nhắn thành phiếu thì xem thêm [phiếu hỗ trợ](ho-tro-khach-hang-xu-ly-phieu).
