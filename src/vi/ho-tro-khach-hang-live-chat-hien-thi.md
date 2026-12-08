---
title: Hiển thị Live chat: chọn trang hiện nút và người được thấy
nav_title: Hiển thị nút chat
description: Chọn Live chat hiện ở mọi trang, chỉ vài trang hoặc trừ vài trang, ai được thấy nút, và nơi tự ẩn như giỏ hàng, thanh toán, Docs, cộng đồng.
---

Thẻ **Hiển thị** trả lời hai câu hỏi: nút chat hiện ở những trang nào, và ai được thấy nó. Nó cũng tự ẩn ở vài nơi mà chat không nên xuất hiện.

## Các tuỳ chọn

| Tuỳ chọn | Lựa chọn |
|:---|:---|
| **Trang** | **Mọi trang** (mặc định), **Chỉ ở** (chỉ các chỗ bạn chọn) hoặc **Trừ** (mọi nơi trừ các chỗ bạn chọn) |
| **Ai thấy** | **Mọi người** (mặc định), **Khách truy cập** (chưa đăng nhập) hoặc **Thành viên** (đã đăng nhập) |
| **Nút nổi** | **Mọi trang** (mặc định), **Trừ** hoặc **Chỉ mở bằng link** |
| **Ẩn ở** | Bốn ô tích ở bảng dưới |

Khi chọn **Chỉ ở** hoặc **Trừ**, hai ô hiện ra: các ô tích loại trang và ô **Đường dẫn**.

## Chọn trang

| Ô tích | Gồm |
|:---|:---|
| **Trang chủ** | Trang chủ của site |
| **Trang** | Các trang tĩnh |
| **Bài viết, blog** | Bài viết |
| **Cửa hàng, sản phẩm** | Chỉ hiện khi có WooCommerce |
| **Tài khoản của tôi** | Chỉ hiện khi có WooCommerce |
| Loại nội dung riêng | Mỗi loại khách xem được (ví dụ tour, tài liệu) có một ô |
| **Kết quả tìm kiếm** | Trang kết quả tìm |
| **Không tìm thấy trang (404)** | Trang lỗi 404 |

Ô **Đường dẫn** nhận mỗi dòng một đường dẫn, `*` là bất kỳ: `/tour/*` là mọi trang tour, và `/lien-he/` là một trang.

## Nút nổi

Mục **Nút nổi** dành cho trang cần chat nhưng nút nổi và bong bóng mời lại vướng, ví dụ che nút **Tiếp** ở bài học.

- **Mọi trang**: nút nổi hiện ở mọi trang đã chọn ở mục **Trang**.
- **Trừ**: nút nổi và bong bóng mời ẩn ở những chỗ bạn chọn. Chọn bằng các ô tích loại trang, hoặc gõ mỗi dòng một mục vào ô: ID trang (`123`), loại bài (`type:lesson`) hoặc đường dẫn (`/bai-hoc/*`).
- **Chỉ mở bằng link**: không có nút nổi. Chat chỉ mở khi khách bấm liên kết `#chat`, `#chat-human`, `#chat-ai` hoặc `#chat-form`, xem [nút chat](ho-tro-khach-hang-live-chat-nut).

Ở trang đã ẩn nút nổi, liên kết `#chat` trong bài vẫn mở được khung chat.

## Nơi chat tự ẩn

Mục **Ẩn ở** có các ô tích, mặc định đều bật:

- **Giỏ hàng, thanh toán**: để chat không làm khách xao nhãng lúc thanh toán.
- **Trang form nhúng**: trang form Fluent Forms dạng landing hoặc hội thoại.
- **Trang Docs**: chỉ hiện khi có Blueky Docs, vì Docs đã có nút gửi yêu cầu hỗ trợ cuối bài.
- **Cộng đồng**: chỉ hiện khi có FluentCommunity, ẩn trong cổng cộng đồng.

::: tip Muốn thử trước
Giữ công tắc **Đang tắt**, chỉnh xong rồi mới bật. Ô xem trước hiện "Khách truy cập chưa thấy nút" khi công tắc đang tắt, và nút **Thiết bị** ở thẻ [Nút](ho-tro-khach-hang-live-chat-nut) quyết định hiện trên điện thoại, máy tính hay cả hai.
:::

## Trang bằng ngôn ngữ khác

Mỗi ngôn ngữ có thể có bộ cài đặt Hiển thị riêng. Với trang bằng ngôn ngữ chưa có bộ riêng, ô **Ngôn ngữ khác** quyết định dùng **Như bộ chính** hay **Ẩn chat**, xem [Live chat đa ngôn ngữ](ho-tro-khach-hang-live-chat-ngon-ngu).

## Bước tiếp theo

Xem [số liệu](ho-tro-khach-hang-live-chat-so-lieu) để biết nút có được dùng ở những trang bạn chọn không, hoặc quay lại [tổng quan Live chat](ho-tro-khach-hang-live-chat-tong-quan).
