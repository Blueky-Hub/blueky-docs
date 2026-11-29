---
title: Sửa footer Blocksy bằng AI
nav_title: Sửa footer bằng AI
description: Nhờ AI đổi hàng, cột và nội dung widget của footer Blocksy. Blueky sao lưu trước mỗi lần ghi, kể cả nội dung widget, và khôi phục được.
---

Module **Footer Blocksy** cho AI đọc và sửa trình dựng footer của Blocksy (theme mod `footer_placements`) cùng sáu vùng widget footer `ct-footer-sidebar-1` đến `ct-footer-sidebar-6`. Cần theme Blocksy và quyền `edit_theme_options`.

## Cách dùng

::: steps
@step Bảo AI đọc footer hiện tại
AI gọi `blocksy-get-footer`: trả các hàng và cột, giá trị từng phần tử (ví dụ `items_per_row`, `footerRowBackground`, chữ bản quyền, mạng xã hội), nội dung khối của sáu vùng widget và danh sách bản sao lưu.

@step Mô tả footer bạn muốn
Ví dụ bốn cột: giới thiệu, liên kết nhanh, liên hệ, mạng xã hội; hàng dưới có dòng bản quyền.

@step AI gọi `blocksy-update-footer`
Blueky sao lưu trước, ghi thay đổi rồi làm mới CSS động của Blocksy.

@step Kiểm tra và hoàn tác nếu cần
Mở site xem lại. Chưa ưng thì nhờ AI gọi `blocksy-restore-footer`.
:::

## Ba phần của một lần sửa

| Trường | Dùng để |
|---|---|
| `rows` | Danh sách hàng, mỗi hàng có `id` (`top-row`, `middle-row` hoặc `bottom-row`) và `columns` là danh sách cột, mỗi cột là danh sách id phần tử (ví dụ `[["widget-area-1"], ["copyright"]]`). Cột `[[]]` làm trống hàng |
| `items` | Đổi giá trị từng phần tử, gộp sâu vào giá trị đang có (ví dụ `{"middle-row": {"items_per_row": "4"}}`) |
| `widgets` | Với mỗi `ct-footer-sidebar-N`, danh sách chuỗi mã khối, mỗi chuỗi là một widget |

Nếu footer chưa từng được lưu trong Customizer, việc sửa hàng hoặc phần tử có thể báo lỗi "Footer section not found". Cách xử lý: mở Customizer, vào Footer một lần để Blocksy lưu cấu hình, rồi làm lại.

## Widget được xử lý thế nào

- Khi ghi `widgets` cho một vùng, các widget khối cũ của vùng đó bị xoá; nội dung của chúng vẫn nằm trong bản sao lưu.
- Widget kiểu cũ (không phải khối) không lưu được nội dung vào bản sao lưu nên được chuyển sang Inactive Widgets.
- Vùng widget chỉ nhận `ct-footer-sidebar-1` đến `ct-footer-sidebar-6`; tên khác bị từ chối.
- Người không có quyền `unfiltered_html` bị lọc HTML trong widget và giá trị phần tử.

::: note Bản sao lưu của footer
Mỗi bản gồm cấu hình `footer_placements` và nội dung các vùng widget, giữ tối đa 10 bản. Chi tiết ở [Sao lưu và khôi phục](giao-dien-blocksy-sao-luu).
:::

Cần chỉnh nền hàng hay khoảng cách mà chưa biết tên tuỳ chọn? Tra bằng `blocksy-list-options` với `scope` là `footer` ([Danh mục, CSS và extension](giao-dien-blocksy-tuy-chinh)). Header đi cùng footer thì xem [Header](giao-dien-blocksy-header).
