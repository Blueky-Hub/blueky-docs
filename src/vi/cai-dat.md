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
Vào **Plugins → Add New → Upload Plugin** của WordPress, chọn tệp zip Blueky, bấm cài rồi **Activate**. Sau đó menu **Blueky** xuất hiện trên thanh bên quản trị, và trang **Tổng quan** có khung **Việc cần làm**.

@step Nhập Mã bản quyền
Ở khung **Việc cần làm** bấm **Nhập mã bản quyền**, hoặc vào **Cài đặt → Mã bản quyền**. Dán mã vào ô **Mã bản quyền** rồi bấm **Lưu mã bản quyền**. Chi tiết nằm ở bài [Nhập và quản lý Mã bản quyền](cai-dat-he-thong-ma-ban-quyen).

@step Bật addon bạn cần
Sau khi lưu mã, Blueky hiện nút **Mở Kho addon**. Ở mỗi addon bấm **Cài và kích hoạt**. Addon hiện ngay trên thanh bên, cài đặt của nó nằm ở **Cài đặt → Addon & module**. Xem [Cài và quản lý addon](cai-dat-he-thong-addon) để biết addon nào cần plugin nào.

@step Cài hai plugin kết nối AI
Nếu **Việc cần làm** có dòng **Kết nối AI với site (MCP)**, bấm **Cài và kích hoạt**. Blueky cài lần lượt **MCP Adapter** và **Enable Abilities for MCP** từ WordPress.org. Cách nối Claude xem ở [Kết nối Claude và AI qua MCP](cai-dat-he-thong-ket-noi-mcp).

@step Làm việc đầu tiên
Mở **Cài đặt**: khung **Bắt đầu từ đây** liệt kê việc còn lại. Sau mã bản quyền là **Điền hồ sơ thương hiệu**, rồi **Kiểm tra thông tin trang web** và **Thêm khoá AI**. Hồ sơ thương hiệu quan trọng nhất vì AI đọc nó trước khi viết trang.
:::

## Kiểm tra đã đúng

- Trang **Mã bản quyền**, dòng **Kết nối**: nhãn xanh **Đã kết nối.**
- Trang **Cập nhật**: mỗi plugin ghi **Mới nhất** hoặc **Có bản mới**, không có lỗi.
- Trang **Tổng quan**, thẻ **Update server**: nhãn **Đã kết nối**.
- Trang **Tổng quan**, khung **Kết nối Agent (MCP)**: nhãn **Sẵn sàng** (khung **Kết nối AI (MCP)** chỉ hiện khi còn thiếu plugin MCP).
- Cột trái của **Cài đặt** không còn chấm đỏ.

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
