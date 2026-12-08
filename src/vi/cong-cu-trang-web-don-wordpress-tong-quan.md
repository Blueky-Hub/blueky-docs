---
title: Dọn WordPress: các công tắc và cách hoạt động
nav_title: Các công tắc dọn dẹp
description: Dọn WordPress là trang cài đặt gom các công tắc an toàn và gọn quản trị của Blueky; xem cách mở, lưu, nhường plugin ASE và FluentAuth.
---

**Dọn WordPress** là một module của Blueky plugin: một trang cài đặt gồm bảy khung công tắc, mỗi công tắc bật một việc dọn dẹp hoặc tiện ích cho WordPress, như tắt bình luận, nhân bản trang hay gửi link xem trước. Nó thay cho các mục tương ứng của plugin Admin and Site Enhancements (ASE), nên bạn không cần cài thêm plugin riêng cho từng việc.

## Mở và lưu cài đặt

::: steps
@step Mở trang
Vào **Cài đặt → Nâng cao → Dọn WordPress**.

@step Bật hoặc tắt công tắc
Mỗi công tắc là một ô tròn có dấu chọn. Rê chuột vào dấu **?** bên cạnh để đọc mô tả đầy đủ. Công tắc có thêm ô nhập (số bản sửa, số ngày, chữ chân trang) thì chỉnh ngay cạnh nó.

@step Bấm Lưu
Cuối trang bấm **Lưu**. Trang hiện thông báo **Đã lưu.** và các thay đổi có hiệu lực ngay.
:::

Chỉ quản trị viên (quyền `manage_options`) lưu được trang này.

## Bảy khung công tắc

| Khung | Công tắc | Trang hướng dẫn |
|---|---|---|
| **Mặc định an toàn** | Tắt bình luận · Giới hạn bản sửa | [Mặc định an toàn và quản trị gọn](cong-cu-trang-web-an-toan-quan-tri) |
| **Quản trị gọn** | Gọn thanh trên cùng · Ẩn tab Trợ giúp · Dọn bảng tin | [Mặc định an toàn và quản trị gọn](cong-cu-trang-web-an-toan-quan-tri) |
| **Danh sách người dùng** | Cột Đăng nhập lần cuối · Cột Ngày đăng ký | [Mặc định an toàn và quản trị gọn](cong-cu-trang-web-an-toan-quan-tri) |
| **Thương hiệu trong quản trị** | Trang đăng nhập có thương hiệu · Logo ở thanh quản trị · Chân trang quản trị | [Thương hiệu trong khu quản trị](cong-cu-trang-web-thuong-hieu-quan-tri) |
| **Công cụ nội dung** | Thay tệp trong Thư viện · Nhân bản trang, bài | [Nhân bản trang, bài và thay tệp](cong-cu-trang-web-cong-cu-noi-dung) |
| **Xuất bản** | Link xem trước bản nháp · Tự đăng bài lỡ lịch | [Link xem trước và bài lỡ lịch](cong-cu-trang-web-xuat-ban) |
| **Link ra ngoài** | Mở tab mới · Thêm nofollow · Mục menu mở tab mới | [Link ra ngoài](cong-cu-trang-web-link-ra-ngoai) |

## Mặc định khi bạn chưa làm gì

Site chưa có plugin ASE thì mọi công tắc đều tắt, trừ **Link xem trước bản nháp** và **Thêm nofollow** (bật sẵn; nofollow chỉ có tác dụng khi **Mở tab mới** được bật). Nếu site từng dùng ASE, lần đầu bạn vào quản trị Blueky chép giá trị ASE đang dùng sang, để khi tắt ASE các việc đó vẫn chạy.

## Khi ASE hoặc FluentAuth đang lo cùng việc

Hai plugin không được chạy cùng một việc hai lần, nên Blueky nhường:

- Mục nào ASE còn bật, bên cạnh công tắc hiện nhãn **ASE đang lo việc này** và liên kết **Tắt bên ASE**. Tắt mục đó ở ASE là Blueky tự chạy tiếp.
- **Trang đăng nhập có thương hiệu** nghỉ khi phần tuỳ chỉnh trang đăng nhập của FluentAuth đang bật. Bên cạnh hiện **FluentAuth đang lo việc này** và liên kết **Tắt bên FluentAuth**.

## Điều khiển bằng AI qua MCP

Hai ability MCP đọc và đổi các công tắc này: `get-wp-tidy-settings` (đọc, kèm danh sách mục ASE còn lo) và `update-wp-tidy-settings` (bật tắt công tắc, đặt số bản sửa từ 1 đến 100; chỉ trường nào bạn gửi mới đổi). Cả hai cần quyền quản trị viên. Cách kết nối AI nằm ở [Cài đặt](cai-dat).

## Tiếp theo

Chọn khung bạn cần ở bảng trên, hoặc quay lại [Tổng quan công cụ trang web](cong-cu-trang-web-tong-quan).
