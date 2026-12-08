---
title: SEO và llms.txt cho trang tài liệu
nav_title: SEO và llms.txt
description: Docs tự thêm thẻ mô tả, schema, sơ đồ trang và bản Markdown llms.txt để Google và AI đọc tài liệu của bạn dễ hơn mà không cần cấu hình.
---

Trang tài liệu có sẵn các phần giúp công cụ tìm kiếm và AI hiểu nội dung, không cần bạn cài thêm. Bạn chỉ cần viết tiêu đề và mô tả tốt ở từng bài.

## SEO của từng bài

Docs chỉnh tiêu đề, mô tả, loại nội dung và sơ đồ trang ngay trong SEOPress, và vẫn chạy khi không có plugin SEO nào. Khi site dùng Yoast SEO, Rank Math, The SEO Framework hoặc All in One SEO, plugin đó tự in thẻ mô tả và Docs không in thêm để khỏi trùng.

| Phần | Cách hoạt động |
|---|---|
| Mô tả | Lấy ô **Mô tả meta**; để trống thì dùng **Mô tả (dưới tiêu đề)**, rồi tóm tắt, rồi đoạn đầu nội dung, cắt khoảng 160 ký tự. Bài có mật khẩu không lộ mô tả |
| Tiêu đề mục lục `/docs/` | “Tài liệu – tên site” |
| Loại nội dung | Mỗi tài liệu khai báo là một bài viết (`og:type` article) |
| Schema | Có TechArticle, BreadcrumbList, FAQPage (lấy từ các khối hỏi đáp thu gọn) và WebPage cho mục lục |
| Sơ đồ trang | Tài liệu vào sơ đồ trang của SEOPress; trang nhóm (thân trống) không có trong sơ đồ |
| Trang bộ tài liệu | Có `noindex` để tránh trùng với trang đầu của bộ |
| Không có plugin SEO | Docs vẫn in thẻ mô tả và đặt tiêu đề cho mục lục |

Điền **Tiêu đề SEO** và **Mô tả meta** ở khung sửa nhanh (xem [Soạn một tài liệu](trang-tai-lieu-soan-bai)). Hai ô này chỉ hiện khi site có plugin SEO.

## llms.txt cho AI

Docs tạo tự động ba loại địa chỉ, chỉ gồm tài liệu đã xuất bản và không đặt mật khẩu:

| Địa chỉ | Nội dung |
|---|---|
| `/llms.txt` | Mục lục: các bộ tài liệu theo ngôn ngữ, mỗi bài một dòng với liên kết Markdown và mô tả |
| `/llms-full.txt` | Toàn văn mọi bài trong một tệp Markdown |
| `/docs/tên-bài.md` (và `/docs/<mã>/tên-bài.md`) | Bản Markdown của từng bài; trỏ canonical về trang HTML gốc để công cụ tìm kiếm không coi là bản trùng |

Kết quả được giữ cho tới khi tài liệu thay đổi, tối đa một ngày. `llms-full.txt` có thể vài MB nên lưu thành tệp trong thư mục tải lên; khi đang dựng lại, yêu cầu khác nhận mã 503 và thử lại sau ít phút. Nếu thư mục gốc site đã có tệp `llms.txt` thật thì tệp đó được ưu tiên. Đa ngôn ngữ đang tắt thì bản dịch không có mặt trong các tệp này.

::: tip Đưa bài vào ngữ cảnh AI nhanh
Nút **Sao chép trang** ở mỗi bài chép bài dưới dạng Markdown, tiện dán vào cuộc trò chuyện với AI.
:::

## Tiếp theo

Để AI tự viết và sửa tài liệu, xem [Ability MCP của Docs](trang-tai-lieu-mcp). Xem trang khách thấy ở [Khách đọc tài liệu](trang-tai-lieu-doc-tren-web).
