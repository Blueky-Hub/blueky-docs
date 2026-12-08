---
title: Sao lưu và khôi phục giao diện Blocksy
nav_title: Sao lưu và khôi phục
description: Cách Blueky tự sao lưu trước mỗi lần AI sửa header, footer, tuỳ chọn hay CSS Blocksy, giữ bao nhiêu bản và khôi phục thế nào.
---

Mọi ability ghi của nhóm Giao diện Blocksy tự lưu một bản sao trước khi đổi, nên bạn luôn quay lại được. Phần dùng chung này do module **Blocksy dùng chung** đảm nhiệm; module không có màn hình hay ability riêng, và các module header, tuỳ chọn cần nó để chạy.

## Mỗi nơi một kho sao lưu

| Sửa gì | Cách khôi phục | Bản sao lưu chứa |
|---|---|---|
| Header | `blocksy-restore-header` | Cấu hình `header_placements` |
| Footer | `blocksy-restore-footer` | Cấu hình `footer_placements` và nội dung các vùng widget footer |
| Tuỳ chọn toàn site, và lần lưu của Hồ sơ thương hiệu | `blocksy-restore-options` | Giá trị các khoá đã đổi |
| Additional CSS | `blocksy-update-custom-css` với `restore_backup_id` | Toàn bộ CSS |

Mỗi kho giữ 10 bản gần nhất; bản cũ hơn bị bỏ. Mỗi bản có id (ngày giờ cộng mã ngắn), thời gian, ghi chú (từ trường `note`, tối đa 200 ký tự, hoặc tên việc, ví dụ "Brand Profile") và danh sách khoá. Các ability đọc trả luôn danh sách bản sao lưu.

## Cách khôi phục

::: steps
@step Xem các bản có sẵn
Nhờ AI đọc header, footer hay tuỳ chọn; kết quả có danh sách `backups`.

@step Chọn bản
Nói với AI bản nào theo ghi chú hoặc thời gian. Không chọn thì lấy bản mới nhất.

@step Khôi phục
AI gọi ability khôi phục tương ứng. Trạng thái hiện tại được sao lưu trước, nên chính việc khôi phục cũng hoàn tác được (kết quả trả `undo_backup_id`).
:::

Khoá chưa từng được lưu trước đó thì khi khôi phục sẽ bị gỡ, tức quay về mặc định của Blocksy. Khôi phục cũng lọc như lúc ghi: khoá nằm ngoài danh sách được phép (vị trí header và footer, menu, widget) bị bỏ qua, và người không có quyền `unfiltered_html` bị lọc HTML.

## Làm mới CSS sau khi ghi

Sau mỗi lần ghi, Blueky xoá bộ nhớ tạm theme mod trong request, tạo lại CSS động của Blocksy và hẹn tạo lại lần nữa ở lượt tải kế tiếp của quản trị, cron, REST hoặc người đã đăng nhập. Khách chưa đăng nhập không bị ghi thêm gì. Nếu giao diện chưa đổi ngay, tải lại trang một lần.

::: note Cần quyền
Mọi việc ở đây cần `edit_theme_options`, ngoài ra CSS cần `edit_css`. Người không có quyền `unfiltered_html` bị lọc HTML trong giá trị ghi vào.
:::

Xem cách dùng từng ability ở [Header](giao-dien-blocksy-header), [Footer](giao-dien-blocksy-footer) và [Tuỳ chọn toàn site](giao-dien-blocksy-tuy-chon); tổng quan ở [Tổng quan giao diện Blocksy](giao-dien-blocksy-tong-quan).
