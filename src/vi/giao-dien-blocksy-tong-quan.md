---
title: Tổng quan giao diện Blocksy
nav_title: Tổng quan
description: Nhờ AI chỉnh header, footer, màu, font và CSS của site dùng theme Blocksy qua Blueky, có sao lưu tự động và khôi phục được.
---

Nếu site của bạn chạy theme Blocksy, Blueky cho AI (qua kết nối MCP) đọc và chỉnh phần giao diện mà bình thường bạn làm trong Customizer: header, footer, màu, font, nút và CSS bổ sung. Mọi lần ghi đều có bản sao lưu để quay lại.

## Nhóm này có gì

Các tính năng ở đây không có màn hình riêng trong quản trị. Chúng là năm module, mỗi module cung cấp một nhóm ability MCP (tiền tố `blueky-site/`) để AI gọi. Bạn bật hoặc tắt từng module ở nhóm **Module có sẵn** của màn **Cài đặt** › **Addon Blueky** (xem [Cài đặt](cai-dat)).

| Module | Làm gì | Trang hướng dẫn |
|---|---|---|
| **Header Blocksy** | Sửa bố cục và từng phần tử header, header trong suốt hoặc dính | [Header](giao-dien-blocksy-header) |
| **Footer Blocksy** | Sửa hàng, cột và widget footer | [Footer](giao-dien-blocksy-footer) |
| **Tuỳ chọn Blocksy** | Đọc và ghi font, màu, nút và các tuỳ chọn toàn site | [Tuỳ chọn toàn site](giao-dien-blocksy-tuy-chon) |
| **Blocksy Customizer** | Tra danh mục tuỳ chọn, sửa Additional CSS, bật tắt extension | [Danh mục, CSS và extension](giao-dien-blocksy-tuy-chinh) |
| **Blocksy dùng chung** | Sao lưu, khôi phục và làm mới CSS cho bốn module trên (không có ability riêng) | [Sao lưu và khôi phục](giao-dien-blocksy-sao-luu) |

## Điều kiện

- Theme đang bật phải là Blocksy. Nếu không, mọi ability trả lỗi "Active theme is not Blocksy." và không đổi gì.
- Người thực hiện cần quyền `edit_theme_options` (quản trị viên có sẵn). Một số việc cần thêm quyền, được nêu ở từng trang.
- Cần đã kết nối AI qua MCP (xem [Cài đặt](cai-dat)).

## Màu và font từ Hồ sơ thương hiệu

Trên site Blocksy, Hồ sơ thương hiệu không giữ bản màu riêng: nó đọc thẳng bảng màu và font của Blocksy, và khi bạn lưu thì ghi ngược vào Blocksy. Cách các màu rơi vào từng ô bảng màu được giải thích ở [Đồng bộ màu và font](giao-dien-blocksy-dong-bo-mau).

## Bắt đầu từ đâu

::: cards 2
- [Đồng bộ màu và font](giao-dien-blocksy-dong-bo-mau) {palette} — Hồ sơ thương hiệu ghi vào bảng màu Blocksy ra sao
- [Header](giao-dien-blocksy-header) {layout-dashboard} — Sắp xếp logo, menu, nút
- [Footer](giao-dien-blocksy-footer) {layers} — Cột, hàng và widget
- [Sao lưu và khôi phục](giao-dien-blocksy-sao-luu) {shield} — Quay lại bản trước khi AI sửa
:::

Muốn thử an toàn, hãy bắt đầu bằng việc nhờ AI chỉ đọc (lấy header hoặc footer hiện tại), rồi mới cho sửa.
