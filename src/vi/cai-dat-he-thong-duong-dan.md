---
title: Chọn cấu trúc đường dẫn cho trang web
nav_title: Đường dẫn
description: Chọn kiểu Tên bài viết cho địa chỉ ngắn dễ đọc, biết khi nào bấm Lưu thay đổi sửa lỗi không tìm thấy trang và vì sao không nên đổi trên site đã có khách.
---

**Cấu trúc đường dẫn** là kiểu địa chỉ của bài viết và trang, ví dụ `/tour-sapa/`. Chọn kiểu ngắn, dễ đọc giúp khách và Google hiểu trang nói về gì. Mục này nằm trong nhóm **Hệ thống & nâng cao** (ghi "ít khi cần") của [trang Cài đặt](cai-dat-he-thong-tong-quan), hoặc nhóm **Thiết lập một lần** ở cột bên trái.

## Cách dùng

Mở **Cài đặt → Cấu trúc đường dẫn**. Đây là trang cài đặt đường dẫn của WordPress, kèm khung **Hướng dẫn nhanh**.

::: steps
@step Chọn Tên bài viết
Địa chỉ dạng /tour-sapa/ ngắn, dễ đọc với Google.

@step Lưu thay đổi
Bấm lưu cũng sửa phần lớn lỗi "không tìm thấy trang" sau khi chuyển site.
:::

::: caution Đừng đổi trên site đã có khách
Đổi mục này trên site đang chạy làm hỏng các đường dẫn cũ đã được chia sẻ hoặc lên Google. Hỏi người phụ trách trước khi đổi. Site mới, chưa có nội dung thì đổi thoải mái.
:::

## Liên quan tới kết nối AI

Địa chỉ MCP của site phụ thuộc vào cài đặt này. Khi site dùng đường dẫn đẹp, địa chỉ có dạng `/wp-json/mcp/...`; khi chưa dùng, Blueky đưa địa chỉ dạng `?rest_route=/mcp/...`. Nếu bạn đổi kiểu đường dẫn sau khi nối Claude, copy lại địa chỉ ở khung **Kết nối Agent (MCP)**, xem [Kết nối qua MCP](cai-dat-he-thong-ket-noi-mcp).

## Gặp lỗi

- Sau khi chuyển site, nhiều trang báo "không tìm thấy": mở trang này và bấm **Lưu thay đổi** mà không đổi gì.
- Bài viết cũ mất địa chỉ sau khi đổi kiểu: đổi lại kiểu cũ, rồi lập kế hoạch chuyển hướng trước khi đổi thật.

## Bước tiếp theo

::: cards 2
- [](cai-dat-he-thong-thiet-yeu-truoc-seo) {list-checks} — Các việc cần làm trước khi bật SEO
- [](cai-dat-he-thong-thong-tin-trang-web) {settings} — Tên site, trang chủ, múi giờ
:::
