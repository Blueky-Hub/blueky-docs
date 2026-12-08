---
title: Danh mục tuỳ chọn, CSS và extension Blocksy
nav_title: Tuỳ chọn, CSS, extension
description: Tra mọi tuỳ chọn Customizer của Blocksy, sửa Additional CSS có sao lưu, bật hoặc tắt extension của Blocksy Companion qua AI.
---

Module **Blocksy Customizer** gồm ba việc phụ trợ: tra danh mục tuỳ chọn trước khi sửa, sửa Additional CSS, và bật hoặc tắt extension của Blocksy Companion. Cần theme Blocksy; mỗi việc có quyền riêng ghi bên dưới.

## Tra danh mục tuỳ chọn

Ability `blocksy-list-options` liệt kê mọi tuỳ chọn Customizer đọc từ Blocksy và Companion đang cài, nên id, kiểu và mặc định luôn khớp site này. Mỗi dòng có id, kiểu (ví dụ chọn màu, kiểu chữ, công tắc, khoảng cách), nhãn, panel, mặc định và giá trị đang lưu.

| Tham số | Ý nghĩa |
|---|---|
| `scope` | `customizer` (mặc định, tuỳ chọn toàn site), `header` hoặc `footer` |
| `item` | Với `header` hoặc `footer`: id phần tử, hoặc `settings` cho cài đặt cấp header hay footer. Bỏ trống thì liệt kê các phần tử có sẵn |
| `search`, `panel` | Lọc theo chữ trong id hoặc nhãn, hoặc theo panel (ví dụ `general`, `header`, `footer`, `blog_posts`, `woocommerce`) |
| `offset`, `limit` | Phân trang, mặc định 100 dòng, tối đa 500 |
| `include_current` | Có kèm giá trị đang lưu hay không (mặc định có) |

Kết quả có dòng `write_with` cho biết ghi bằng ability nào: toàn site đi qua `blocksy-update-options` ([Tuỳ chọn toàn site](giao-dien-blocksy-tuy-chon)), phần tử header hay footer đi qua `items` của [Header](giao-dien-blocksy-header) và [Footer](giao-dien-blocksy-footer).

## Additional CSS

- `blocksy-get-custom-css` trả CSS đang dùng và danh sách bản sao lưu (id, thời gian, ghi chú, độ dài).
- `blocksy-update-custom-css` thay hẳn (`mode` là `replace`, mặc định) hoặc nối thêm (`append`) vào Additional CSS. Có thể truyền `restore_backup_id` để khôi phục một bản thay vì ghi mới.
- Trước mỗi lần ghi hay khôi phục, CSS hiện tại được sao lưu.
- Cần thêm quyền `edit_css` (trên multisite chỉ super admin). CSS không được chứa `</`.
- Additional CSS tối đa 500 KB, tính cả sau khi nối thêm ở chế độ `append`; quá mức thì ability báo lỗi và không ghi. Ghi chú sao lưu (`note`) tối đa 200 ký tự.

::: tip Ưu tiên tuỳ chọn có sẵn
Với màu, dùng biến của bảng màu như `var(--theme-palette-color-1)` hoặc tuỳ chọn Customizer, chỉ viết CSS khi tuỳ chọn không đáp ứng được.
:::

## Extension của Blocksy Companion

- `blocksy-list-extensions` liệt kê extension: id, tên, đang bật hay không, có dùng được trên site không và có cần bản Pro không. Cần Blocksy Companion đang chạy.
- `blocksy-set-extension` bật hoặc tắt một extension (tham số `id` và `active`), chạy qua API của Companion nên các bước kích hoạt của extension vẫn chạy. Cần quyền `install_plugins`. Extension không có sẵn trên site (ví dụ cần giấy phép Pro) bị từ chối.
- Sau khi bật, tuỳ chọn của extension xuất hiện trong `blocksy-list-options`.

Cách khôi phục các bản sao lưu: [Sao lưu và khôi phục](giao-dien-blocksy-sao-luu).
