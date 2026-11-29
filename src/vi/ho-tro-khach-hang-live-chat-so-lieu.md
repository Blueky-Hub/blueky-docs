---
title: Số liệu Live chat: lượt mở, bấm quà, liên hệ và đơn hàng
nav_title: Số liệu
description: Đọc thẻ Số liệu của Live chat: bốn số chính, hành trình khách truy cập qua 5 nhóm, biểu đồ 14 ngày và cách mỗi con số được đếm.
---

Thẻ **Số liệu** đếm trên chính site của bạn, không gửi dữ liệu cho bên thứ ba. Số liệu tính 7 ngày qua và không tính quản trị viên. Dữ liệu giữ 60 ngày.

## Bốn số chính

Luôn thấy ngay ở đầu thẻ, kèm chênh lệch so với 7 ngày trước đó:

| Số | Nghĩa |
|:---|:---|
| **lượt mở khung chat** | Khách mở khung hoặc bảng chọn |
| **lượt bấm quà** | Khách bấm thẻ nhận quà |
| **đăng ký quà từ chat** | Người đăng ký nhận quà có đi qua chat |
| **liên hệ mới** | Khách mới để lại email |

Dòng bên dưới tóm tắt: tỉ lệ phiên ghé mở khung chat, tỉ lệ AI trả lời được và số đơn hàng sau khi dùng chat.

## Xem chi tiết

Bấm **Xem chi tiết** để mở **Hành trình khách truy cập** với hai cột 7 ngày và 30 ngày. Có ô **Ẩn dòng bằng 0**. Mỗi nhóm hiện số tổng và tỉ lệ sang nhóm kế tiếp.

| Nhóm | Các dòng |
|:---|:---|
| **Tiếp cận** | **Phiên ghé trang**, **Lời mời đã hiện**, **Bấm lời mời**, **Mở khung** |
| **Chọn** | **Chọn: nhắn tin**, **Chọn: hỏi AI**, **Chọn: để lại lời nhắn**, **Hỏi nhanh** |
| **Quà và cộng đồng** | **Bấm quà**, **Đăng ký quà từ chat**, **Thẻ cộng đồng** |
| **Kênh** | Mỗi kênh đang dùng một dòng (số lần bấm) |
| **Kết quả** | **Tin nhắn đã gửi**, **Câu hỏi của khách hàng**, **Liên hệ mới (để lại email)**, **Đơn hàng sau khi dùng chat** |
| **Trợ lý AI** | **Câu hỏi cho AI**, **AI trả lời được**, **AI chuyển cho bạn**. Chỉ hiện khi trợ lý AI đang bật và hoạt động |

Phía dưới là biểu đồ cột **14 ngày qua**, mỗi ngày một cột; ô chọn **Chỉ số** để xem từng dòng ở trên.

## Mỗi số được đếm thế nào

- **Phiên ghé trang**: một lần mỗi lượt ghé của một trình duyệt.
- **Mở khung**: một lần mỗi lượt xem trang.
- **Kênh và quà**: mỗi lần bấm.
- **Đơn hàng**: đơn WooCommerce của khách truy cập đã dùng chat trong 30 ngày, nhận ra qua cookie `bkc_chat` của chính site.

Chưa có khách nào vào trang có nút chat thì thẻ ghi "Chưa đếm được lượt ghé nào".

::: note Dữ liệu cho GA4 và GTM
Ngoài số liệu này, mỗi lần bấm kênh còn đẩy sự kiện `bk_chat_click` vào `dataLayer`, để bạn đo thêm bằng GTM hoặc GA4.
:::

## Bước tiếp theo

Chưa thấy lượt mở nào? Kiểm tra [hiển thị](ho-tro-khach-hang-live-chat-hien-thi) và [nút chat](ho-tro-khach-hang-live-chat-nut). Muốn tăng liên hệ thì thử [thẻ nhận quà và lời mời](ho-tro-khach-hang-live-chat-loi-moi).
