---
title: Màn Tổng quan của Blueky: việc cần làm và số liệu
nav_title: Màn Tổng quan
slug: blueky-one-dashboard
description: Màn Tổng quan là trang đầu của Blueky: việc còn thiếu, số addon, module, cập nhật, kết nối AI và bảng plugin đang chạy trên site.
---

Màn **Tổng quan** là bảng tóm tắt của Blueky. Nó không còn trên thanh bên (bấm **Blueky** trên menu WordPress sẽ vào danh sách **Bài viết**); bạn mở nó bằng địa chỉ `/wp-admin/admin.php?page=blueky&view=overview`. Nó cho biết site còn thiếu việc gì, plugin Blueky nào đang chạy ở phiên bản nào và có bản cập nhật chờ hay không.

## Cách dùng

::: steps
@step Làm hết việc cần làm
Nếu có khung **Việc cần làm**, mỗi dòng là một việc site còn thiếu kèm nút để làm ngay. Làm xong thì dòng đó biến mất; không còn việc nào thì cả khung ẩn đi.

@step Hoàn thiện hồ sơ thương hiệu
Khi **Hồ sơ thương hiệu** chưa đủ, mục này trong **Cài đặt** có nhãn **Chưa xong**. Bấm vào mục đó để điền tiếp.

@step Xem plugin trên site
Bảng **Trên site này** liệt kê từng plugin Blueky cùng phiên bản và trạng thái. Bấm **Mở** để vào màn hình đầu tiên của plugin đó.

@step Xem số liệu nhanh
Các thẻ bên dưới tóm tắt những gì site đang có; bấm vào một thẻ để mở trang chi tiết.
:::

::: tip Đi nhanh
Bấm logo Blueky ở đầu thanh bên để mở trang web hoặc quay về trang quản trị WordPress. Xem thêm ở [Thanh bên và menu logo](lam-quen-blueky-thanh-ben).
:::

## Những khối trên màn Tổng quan

Đầu trang có dòng thông tin: tên miền của site, **Blueky Master** kèm số phiên bản và số phiên bản **WordPress**.

| Khối | Cho biết gì | Ai thấy |
|---|---|---|
| **Việc cần làm** | Việc còn thiếu: **Nhập mã bản quyền** (nút cùng tên) và **Kết nối AI với site (MCP)** (nút **Cài và kích hoạt**) | Superadmin |
| Thẻ **Addon** | Số addon đã đăng ký với Blueky | Superadmin |
| Thẻ **Module** | Số module đang bật trên tổng số module có sẵn | Superadmin |
| Thẻ **Cập nhật** | Số bản đang chờ cài, nhãn **Có bản mới** hoặc **Mới nhất** | Superadmin |
| Thẻ **Máy chủ cập nhật** | Tình trạng nhận cập nhật: **Chưa có mã bản quyền**, **Đã kết nối** hoặc **Lỗi** | Superadmin |
| **Kết nối Agent (MCP)** | Địa chỉ MCP và **Cài đặt Agent** để dán vào Claude Desktop, Claude Code, Cursor; nhãn **Sẵn sàng** hoặc **MCP chưa sẵn sàng** | Superadmin |
| **Trên site này** | Bảng Plugin, Phiên bản, Trạng thái (**Mới nhất**, **Có bản mới** hoặc **Từ repo**); nút **Thêm addon** | Mọi quản trị viên (nút **Thêm addon** chỉ Superadmin) |
| **Nhanh trong ngày** | Thẻ tóm tắt của các plugin đang bật, mỗi thẻ có liên kết **Mở →** | Tuỳ quyền của từng thẻ |
| **Kết nối AI (MCP)** | Trạng thái hai plugin MCP cần cài | Chỉ hiện khi còn thiếu plugin MCP |

Mỗi thẻ số liệu là một liên kết: **Addon** và **Module** mở **Addon Blueky**, **Cập nhật** mở trang **Cập nhật**, **Máy chủ cập nhật** mở trang **Mã bản quyền**.

::: note Superadmin là gì
Superadmin là quyền riêng của Blueky, cao hơn quản trị viên thường: quản lý được addon, module, cập nhật và mã bản quyền. Quản trị viên khác vẫn vào được màn Tổng quan nhưng không thấy các khối trên cột Superadmin.
:::

## Hai nút ở đầu trang

- **Kiểm tra cập nhật** (chỉ Superadmin): hỏi máy chủ Blueky ngay thay vì chờ, rồi mở trang **Cập nhật**.
- **Thay đổi**: mở nhật ký thay đổi của mọi plugin Blueky.

## Kết nối AI từ màn Tổng quan

Khung **Kết nối Agent (MCP)** đưa địa chỉ MCP của site và cài đặt mẫu để dán vào Claude Desktop, Claude Code hay Cursor. Agent đăng nhập bằng **Mật khẩu ứng dụng** của tài khoản bạn, không dùng mật khẩu thật. Cách làm từng bước nằm ở bài [Kết nối Claude và AI qua MCP](cai-dat-he-thong-ket-noi-mcp).

## Bước tiếp theo

Đi tiếp tới [trang Cài đặt](lam-quen-blueky-trang-cai-dat) để làm các việc nên thiết lập một lần, hoặc xem [các nút trên thanh trên](lam-quen-blueky-thanh-tren).
