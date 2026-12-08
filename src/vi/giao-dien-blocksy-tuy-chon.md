---
title: Đổi font, màu và nút toàn site Blocksy
nav_title: Font, màu và nút
description: Đọc và ghi các tuỳ chọn Customizer toàn site của Blocksy như font, bảng màu, nút, bo góc, có kiểm tra khoá và kiểu giá trị trước khi ghi.
---

Module **Tuỳ chọn Blocksy** đọc và ghi các tuỳ chọn Customizer toàn site (theme mod) như `rootTypography`, `h1Typography` đến `h6Typography`, `colorPalette`, `buttonRadius`. Phần header và footer có module riêng ([Header](giao-dien-blocksy-header), [Footer](giao-dien-blocksy-footer)).

## Cách dùng

::: steps
@step Tìm tên tuỳ chọn
Nhờ AI tra bằng `blocksy-list-options` ([Danh mục, CSS và extension](giao-dien-blocksy-tuy-chinh)) để biết id, kiểu và mặc định.

@step Đọc giá trị hiện tại
AI gọi `blocksy-get-options` với `keys`. Khoá chưa từng lưu trả `null` (Blocksy dùng mặc định). Mỗi lần đọc tối đa 100 khoá. Không truyền `keys` thì nhận danh sách các khoá đã lưu.

@step Ghi giá trị mới
AI gọi `blocksy-update-options` với `values` (khoá và giá trị) và/hoặc `remove` (danh sách khoá đặt lại về mặc định của Blocksy). Có thể kèm `note` để ghi chú vào bản sao lưu.

@step Hoàn tác nếu cần
`blocksy-restore-options` khôi phục bản gần nhất hoặc bản có `backup_id` chỉ định.
:::

## Quy tắc giá trị

| Kiểu | Cách ghi |
|---|---|
| Công tắc | `"yes"` hoặc `"no"` |
| Màu | `{"default": {"color": "#hex"}}` |
| Logo (`custom_logo`) | Mã (ID) của ảnh trong Thư viện |
| Kiểu chữ | Cần đủ 7 khoá: `family`, `variation`, `size`, `line-height`, `letter-spacing`, `text-transform`, `text-decoration` |
| Giá trị là đối tượng | Gộp sâu vào giá trị đang lưu |
| Giá trị đơn hoặc danh sách | Thay hẳn |

Font Google tự tải khi chọn. `variation` đi từ `n1` đến `n9` (chữ thẳng) và `i1` đến `i9` (chữ nghiêng).

## Các kiểm tra trước khi ghi

- Khoá không có trong danh mục Customizer của Blocksy đang cài bị từ chối, trừ khi gửi `"force": true`. `force` chỉ dành cho người có quyền `unfiltered_html`.
- Sai kiểu so với mặc định (đối tượng thay vì giá trị đơn, hoặc ngược lại) bị từ chối với lời nhắc xem mặc định.
- Các khoá `header_placements`, `footer_placements`, `nav_menu_locations`, `sidebars_widgets`, `custom_css_post_id` luôn bị chặn ở đây vì đã có cách riêng: module Header, Footer, gán menu, widget và Additional CSS.
- Khoá chỉ gồm chữ, số, `_` và `-`, tối đa 64 ký tự.

::: tip Muốn đổi màu và font cả thương hiệu
Dùng Hồ sơ thương hiệu thay vì sửa tay từng ô: xem [Đồng bộ màu và font](giao-dien-blocksy-dong-bo-mau).
:::

Bản sao lưu của module này giữ 10 bản gần nhất, dùng chung với bản Hồ sơ thương hiệu tạo ra ([Sao lưu và khôi phục](giao-dien-blocksy-sao-luu)).
