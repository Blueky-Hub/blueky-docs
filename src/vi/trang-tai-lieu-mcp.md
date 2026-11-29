---
title: Ability MCP của Trang tài liệu
nav_title: Ability MCP
description: Tra các ability MCP của Docs để Claude liệt kê, đọc, tạo, sửa tài liệu và chạy đồng bộ GitHub qua kết nối AI của Blueky.
---

Khi bạn đã kết nối site với Claude qua MCP (kết nối AI), Docs thêm tám ability để AI làm việc với tài liệu. Nhãn và mô tả của chúng chỉ có tiếng Anh vì dành cho AI. Ability chạy với quyền của tài khoản WordPress đã kết nối: chỉ sửa được tài liệu mà tài khoản đó sửa được.

## Ability về tài liệu

| Ability | Làm gì |
|---|---|
| `blueky-docs/list-docs` | Liệt kê cây tài liệu theo thứ tự (id, tiêu đề, cha, cấp, trạng thái, bộ, ngôn ngữ, URL, mô tả, icon) cùng các bộ. Lọc theo `set`, `lang`, `status`, `search` |
| `blueky-docs/get-doc` | Một tài liệu, kèm nội dung dạng Markdown (mặc định) hoặc khối thô |
| `blueky-docs/create-doc` | Tạo tài liệu từ Markdown hoặc khối. Mặc định là nháp; đặt `parent` để lồng, `menu_order` để chọn vị trí, `set` cho tài liệu gốc, `lang` khi đa ngôn ngữ |
| `blueky-docs/update-doc` | Chỉ đổi các trường bạn gửi: tiêu đề, nội dung, mô tả, icon, trạng thái, `parent`, `menu_order`, `set` |

`status` nhận `draft`, `pending`, `publish`, `private`. Không có quyền xuất bản thì bài thành chờ duyệt. Nội dung Markdown không cần lặp tiêu đề bằng `#` mà bắt đầu từ `##`. Nên gọi `list-docs` trước khi tạo để đặt bài vào đúng cha.

## Ability về đồng bộ GitHub

| Ability | Làm gì |
|---|---|
| `blueky-docs/sync` | Đồng bộ hai chiều; tham số `repo`, `branch`, `direction`, `dry_run`, `force`, `overwrite` |
| `blueky-docs/sync-pull` | Chỉ kéo từ kho về |
| `blueky-docs/sync-status` | Kho, nhánh, lịch, hướng, chính sách xung đột, commit đã đồng bộ và kết quả lần chạy gần nhất |
| `blueky-docs/sync-delete` | Xoá có chủ ý, từng bài (`lang/khoá`), không có xoá hàng loạt |

Hãy dùng `dry_run` trước để xem sẽ đổi gì. `sync-delete` với `side` là `wp` chuyển bài đã mất khỏi kho vào thùng rác; `repo` xoá tệp của bài đang ở thùng rác khỏi GitHub (cần token). Nên hỏi người dùng trước khi gọi.

::: note Token không qua MCP
Token GitHub và secret webhook không bao giờ lộ qua MCP. Dán token ở trang **Cài đặt Docs**; xem [Thiết lập đồng bộ GitHub](trang-tai-lieu-github-cai-dat).
:::

## Tiếp theo

Hiểu kết quả đồng bộ ở [Xung đột và việc xoá khi đồng bộ](trang-tai-lieu-github-xung-dot), và cú pháp bài viết ở [Khối và cú pháp Markdown](trang-tai-lieu-khoi-markdown).
