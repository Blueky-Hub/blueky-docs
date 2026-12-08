---
title: Cài đặt và kích hoạt Blueky
nav_title: Cài đặt
description: Cài plugin Blueky, nhập Mã bản quyền, bật addon và nối AI với trang web. Làm lần lượt từng bước, mất khoảng 10 phút.
---

Bài này đưa một trang WordPress từ trống đến khi Blueky chạy đủ: plugin đã bật, Mã bản quyền (License Key) đã nhận, addon cần dùng đã cài và AI kết nối được. Bạn chỉ làm một lần cho mỗi trang web.

## Trước khi bắt đầu

::: tip Bạn cần
- Một trang WordPress và tài khoản Quản trị viên.
- Mã bản quyền do Blueky cấp. Một mã gắn với một địa chỉ web; mã này mở khoá cập nhật và Kho addon cho Blueky cùng mọi addon trong mã. Chưa có mã thì liên hệ Blueky.
- WordPress 6.9 trở lên nếu bạn muốn nối AI (bước 4).
:::

## Các bước

::: steps
@step Cài và bật plugin Blueky
Vào **Plugins → Add New → Upload Plugin** của WordPress, chọn tệp zip Blueky, bấm cài rồi **Activate**. Sau đó menu **Blueky** xuất hiện trong menu quản trị WordPress. Mở nó, bạn vào thẳng danh sách **Bài viết**; dấu **!** cạnh **Cài đặt** trên thanh bên nhắc bạn nhập mã bản quyền.

@step Nhập Mã bản quyền
Bấm **Cài đặt** ở chân thanh bên, chọn mục **Nâng cao**, rồi chọn **Mã bản quyền** ở ô chọn đầu trang. Dán mã vào ô **Mã bản quyền** rồi bấm **Lưu mã bản quyền**. Chi tiết nằm ở bài [Nhập và quản lý Mã bản quyền](cai-dat-he-thong-ma-ban-quyen).

@step Bật addon bạn cần
Sau khi lưu mã, Blueky hiện nút **Mở Kho addon**. Ở mỗi addon bấm **Cài và kích hoạt**. Addon hiện ngay trong tab **Đã cài** của trang **Addon**, màn riêng của nó mở từ **Addon → Ứng dụng khác**, và cài đặt của nó nằm ở **Cài đặt → Nâng cao**. Xem [Cài và quản lý addon](cai-dat-he-thong-addon) để biết addon nào cần plugin nào.

@step Cài hai plugin kết nối AI
Mở màn [Tổng quan](lam-quen-blueky-man-tong-quan). Nếu khung **Việc cần làm** có dòng **Kết nối AI với site (MCP)**, bấm **Cài và kích hoạt**. Blueky cài lần lượt **MCP Adapter** và **Enable Abilities for MCP** từ WordPress.org. Cách nối Claude xem ở [Kết nối Claude và AI qua MCP](cai-dat-he-thong-ket-noi-mcp).

@step Làm việc đầu tiên
Mở **Cài đặt**: trang đầu tiên là **Hồ sơ thương hiệu**. Khung **Bắt đầu từ đây** (xem [Trang Cài đặt](lam-quen-blueky-trang-cai-dat)) liệt kê việc còn lại: sau mã bản quyền là **Điền hồ sơ thương hiệu**, rồi **Kiểm tra thông tin trang web** và **Thêm khoá AI**. Hồ sơ thương hiệu quan trọng nhất vì AI đọc nó trước khi viết trang.
:::

## Kiểm tra đã đúng

- Trang **Mã bản quyền**, dòng **Kết nối**: nhãn xanh **Đã kết nối.**
- Trang **Cập nhật**: mỗi plugin ghi **Mới nhất** hoặc **Có bản mới**, không có lỗi.
- Màn **Tổng quan**, thẻ **Máy chủ cập nhật**: nhãn **Đã kết nối**.
- Màn **Tổng quan**, khung **Kết nối Agent (MCP)**: nhãn **Sẵn sàng** (khung **Kết nối AI (MCP)** chỉ hiện khi còn thiếu plugin MCP).
- Mục **Cài đặt** trên thanh bên không còn huy hiệu số hay dấu **!**.

## Gặp lỗi

| Bạn thấy | Làm gì |
|---|---|
| "Mã không hợp lệ hoặc đã bị thu hồi" | Dán lại mã từ email bạn nhận, hoặc liên hệ Blueky. |
| "Mã này thuộc tên miền khác" | Nhờ Blueky thêm tên miền của site vào mã. |
| "Mã bản quyền của bạn không gồm addon này" | Mã không có addon đó; nhờ Blueky bổ sung. |
| Chip "Cần WordPress 6.9+" | Cập nhật WordPress rồi cài lại plugin MCP. |
| "Nhờ quản trị viên cài" | Tài khoản của bạn chưa có quyền cài plugin. |

Còn vướng thì [gửi yêu cầu cho Blueky](lam-quen-blueky-ho-tro).

## Bước tiếp theo

::: cards 2
- [](cai-dat-he-thong-tong-quan) {settings} — Xem trang Cài đặt có gì
- [](cai-dat-he-thong-thiet-yeu-truoc-seo) {list-checks} — Thiết lập thông tin site trước khi bật SEO
:::
