---
title: Trợ lý AI trong Live chat trả lời từ tài liệu của bạn
nav_title: Trợ lý AI
description: Bật trợ lý AI cho khung chat: điều kiện cần có, cách nó chỉ trả lời từ tài liệu Docs, khi nào chuyển cho bạn và các giới hạn chống lạm dụng.
---

Trợ lý AI trả lời khách truy cập ngay trong khung chat, chỉ dựa trên Kho sự thật là các bài Docs đã xuất bản của bạn, kèm liên kết nguồn. Câu nào không biết, trợ lý chuyển cho bạn: khách để lại lời nhắn.

## Điều kiện để bật

Thẻ **Khung chat** hiện dòng **Trợ lý AI chưa bật** kèm nút **Bật trong 2 phút** khi còn thiếu một điều kiện. Cửa sổ **Trợ lý AI** liệt kê ba điều kiện, mỗi điều kiện có dấu tích hoặc dấu cấm và nút **Làm ngay**:

| Điều kiện | Làm ở đâu |
|:---|:---|
| Addon **Blueky Docs** (Kho sự thật) | Bật trong Kho addon |
| **Khoá AI** ở Cài đặt AI | Nút **Mở Cài đặt AI** trong cửa sổ |
| Ít nhất 1 bài Docs đã xuất bản | Viết và xuất bản một bài Docs |

Khi đủ điều kiện, lựa chọn **Hỏi trợ lý AI** ở mục **Khách truy cập thấy gì** hoạt động và có thể bật tắt.

## Cho AI đọc thêm nội dung

Mặc định AI chỉ đọc bài Docs. Ở thẻ **Khung chat**, mục **AI đọc thêm** cho AI đọc thêm các bài đã xuất bản của loại bài bạn tích (ví dụ bài học) và các trang theo ID (cách nhau dấu phẩy). Tối đa 200 bài, mỗi bài 20.000 ký tự. Khách hỏi từ một trang trong số này thì AI luôn đọc trang đó.

::: caution Nội dung thành viên
Nội dung chỉ dành cho thành viên cũng đọc được qua AI. Chỉ chọn thứ bạn sẵn lòng chia sẻ.
:::

Mục **Mở từ link trong bài** có ô **Điền sẵn tên trang**. Khách bấm liên kết `#chat` trong một bài thì ô tin nhắn có sẵn chữ **Chữ điền sẵn**, trong đó `{title}` là tên trang.

## Trợ lý hoạt động thế nào

::: steps
@step Khách gõ câu hỏi
Ở màn **Hỏi trợ lý AI**, hoặc ở ô **Hỏi nhanh** của màn đầu khi bạn bật ô đó.

@step Trợ lý tìm trong tài liệu
Site gửi cho AI câu hỏi, vài lượt trước của cuộc trò chuyện, 5 đoạn tài liệu khớp nhất và mục lục tài liệu. Tên và email của khách không được gửi.

@step Trả lời kèm nguồn
Khách thấy câu trả lời kèm mục **Nguồn** là các trang Docs trợ lý đã dùng. Dưới khung có dòng "Câu trả lời lấy từ tài liệu của …, đôi khi chưa chính xác."

@step Chuyển cho bạn khi cần
Nếu trợ lý không trả lời được hoặc khách muốn gặp người, khung gợi ý mở phiếu hoặc gửi tin nhắn. Khi đó cuộc trò chuyện với trợ lý được đính kèm vào tin nhắn.
:::

Khi có lỗi, khách thấy **Đang trả lời…** rồi nút **Thử lại**. Bạn đặt tên hiện cho trợ lý ở ô **Tên trợ lý** và mô tả dưới thẻ ở ô **Mô tả trợ lý AI**.

::: note Lời của trợ lý không phải cam kết
Bản ghi cuộc trò chuyện đính kèm do trình duyệt của khách gửi lên và site không xác minh được. Nhân viên đừng coi lời của trợ lý là cam kết.
:::

## Giới hạn chống lạm dụng

| Giới hạn | Mức |
|:---|:---|
| Câu hỏi cho AI mỗi địa chỉ IP | 20 câu trong 10 phút |
| Câu hỏi cho AI mỗi ngày | 300 câu cho khách vãng lai, một quỹ riêng cho người đã đăng nhập |
| Độ dài một câu hỏi | 800 ký tự |
| Tin nhắn gửi bởi khách chưa đăng nhập | 5 tin mỗi giờ mỗi IP |

Vượt giới hạn, khách thấy lời nhắn chờ vài phút hoặc gửi tin nhắn cho bạn. Số câu AI trả lời được và số câu chuyển cho bạn có trong [số liệu](ho-tro-khach-hang-live-chat-so-lieu).

## Bước tiếp theo

Xem tin nhắn khách để lại đi đâu ở [tin nhắn và liên hệ](ho-tro-khach-hang-live-chat-tin-nhan), và chỉnh các thẻ khác ở [khung chat](ho-tro-khach-hang-live-chat-khung-chat).
