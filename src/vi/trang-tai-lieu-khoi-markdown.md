---
title: Khối và cú pháp Markdown của Docs
nav_title: Khối và cú pháp
description: Tra cú pháp Markdown và các khối Docs như ghi chú, bước, tab, thẻ, video, album để viết bài đẹp mà không cần code.
---

Tài liệu viết bằng Markdown thường, cộng thêm các khối Docs bắt đầu bằng `::: tên` và kết thúc bằng `:::`. Site tự chuyển chúng thành khối WordPress và chuyển ngược lại khi bạn mở lại để sửa. Bộ khối `bkd/*` do plugin Blueky cung cấp, nên chỉ cần Blueky đang chạy.

## Markdown thường

| Viết | Kết quả |
|---|---|
| `## Tiêu đề` đến `######` | Tiêu đề; bài bắt đầu ở `##` vì tiêu đề trang đã là H1 |
| `**đậm**`, `_nghiêng_`, `` `mã` `` | Định dạng chữ |
| `- mục` hoặc `1. mục` | Danh sách, thụt hai dấu cách để lồng |
| `> trích dẫn`, `---` | Trích dẫn, đường kẻ |
| Khối mã có tên ngôn ngữ | Khối mã có nhãn ngôn ngữ |
| Bảng dùng dấu `\|` | Bảng, dòng thứ hai căn lề (`:---`, `:---:`, `---:`) |
| `[chữ](khoá-trang)` | Liên kết sang tài liệu khác |
| `![mô tả](/assets/…)` đứng một dòng | Ảnh |
| `[^1]` và dòng `[^1]: ghi chú` | Chú thích cuối trang |

## Các khối Docs

| Khối | Dùng để |
|---|---|
| `::: note`, `tip`, `caution`, `danger` | Ghi chú có tiêu đề tuỳ chọn |
| `::: banner tip` | Dải thông báo một dòng |
| `::: steps` với `@step Tên` | Các bước đánh số |
| `::: tabs` với `@tab Nhãn` | Tab; thêm khoá sau `tabs` để các nhóm tab cùng khoá đổi cùng lúc |
| `::: cards 2` | Lưới thẻ (1 đến 4 cột): `- [Tên](khoá) {icon} — mô tả` |
| `::: details Câu hỏi` | Hộp thu gọn kiểu hỏi đáp |
| `::: status` | Thẻ trạng thái với `eyebrow:`, `badge:`, `title:`, `meta:` |
| `::: video liên-kết Tên` | Trình phát cho YouTube, Vimeo, tệp mp4/webm/mov hoặc luồng m3u8 |
| `::: playlist` | Danh sách phát YouTube |
| `::: album 3/2` | Thư viện ảnh hoặc video |
| Khối mã tên `tree` | Cây thư mục |
| Khối mã tên `prompt` | Hộp lời nhắc cho AI có nút sao chép |

Thẻ trong `cards` để trống tên (`[](khoá)`) sẽ lấy tiêu đề của tài liệu đích. Video chỉ nạp trình phát khi khách bấm phát, nên trang vẫn nhẹ.

## Trường đầu bài (frontmatter)

Ở thẻ **Nội dung (Markdown)** và ở kho GitHub, đầu mỗi bài là khối `---` chứa `title` (bắt buộc), `slug`, `status` (`publish`, `draft`, `private`, `pending`), `description`, `icon` và `hide_toc: true`. Khoá khác được giữ nguyên khi đồng bộ.

::: tip Muốn xem ví dụ thật?
Chèn khối bằng nút **Chèn khối** ở khung sửa, rồi xem dòng Markdown mà nó sinh ra. Hướng dẫn đầy đủ nằm ở **Hướng dẫn cú pháp** ngay trong khung.
:::

## Tiếp theo

Quay lại [Soạn một tài liệu](trang-tai-lieu-soan-bai) để áp dụng, hoặc viết trực tiếp ở kho GitHub theo [Thiết lập đồng bộ GitHub](trang-tai-lieu-github-cai-dat).
