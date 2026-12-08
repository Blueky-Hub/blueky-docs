---
title: Thanh Blueky ngoài trang web
nav_title: Thanh Blueky
description: Thanh nổi ở đáy trang khi bạn đăng nhập, để về quản trị, sửa trang đang xem, xem như khách, xem trên điện thoại và thu gọn khi cần.
---

Khi bạn đăng nhập và mở một trang ngoài site, Blueky ẩn thanh quản trị WordPress và thay bằng **thanh Blueky**: một thanh nổi ở giữa đáy màn hình. Thanh WordPress dẫn về Bảng tin và hay đè lên header, menu của theme trên điện thoại; thanh Blueky tránh được cả hai chuyện đó.

Thanh hiện với người có quyền sửa bài (`edit_posts`) ở mọi trang ngoài site. Nó không hiện trong cổng FluentCommunity, trong khung xem trước Tuỳ chỉnh và trên các trang form đứng riêng (Fluent Forms) vì sẽ đè lên form.

## Các nút trên thanh

| Nút | Làm gì |
|---|---|
| **Logo Blueky ▾** (hiện nhãn **Menu Blueky**) | Mở menu: **Về quản trị**, **Phiếu hỗ trợ** (khi có phiếu đang chờ, kèm số), **Tuỳ chỉnh** (mở Tuỳ chỉnh giao diện đúng trang đang xem), **Đăng xuất**. Có việc chờ thì nút hiện chấm và nhãn "n việc đang chờ". |
| **Sửa trang này ▾** | **Trực quan** (hoặc **Sửa trang này**) mở trình soạn khối; **Markdown** mở ngăn soạn Markdown ngay tại trang. Trang danh mục, thẻ thì hiện **Sửa** kèm tên loại mục. |
| **Xem như** | **Quản trị**, **Thành viên** (cần Blueky Community), **Người lạ**. Xem [Xem như](cong-cu-trang-web-xem-nhu). |
| **Máy tính / Điện thoại** | **Điện thoại** mở chính trang này trong khung rộng 390 px ngay trong tab, để xem trên điện thoại và chia sẻ màn hình được. **Máy tính** đưa về xem bình thường. |
| **Làm mới trang này** | Xoá bộ nhớ đệm LiteSpeed của đúng trang đang xem; chỉ hiện khi site có LiteSpeed Cache. |
| **Như lần đầu** | Xoá ghi nhớ của khung chat: lời mời đã hiện, quà đã bấm, thẻ đang mở, để thử như khách mới. |
| **Ẩn thanh** | Thu thanh thành một nút tròn có logo; bấm nút để mở lại. Trình duyệt nhớ lựa chọn cho lần sau. |

Trên điện thoại, thanh mặc định thu gọn thành nút tròn. Màn hẹp dưới 768 px chỉ hiện biểu tượng, tên nằm ở chú thích khi chạm hoặc rê chuột.

## Cách dùng

::: steps
@step Mở trang cần sửa
Đăng nhập và mở trang ngoài site.

@step Chọn việc
Bấm **Sửa trang này** để sửa, **Điện thoại** để xem trên điện thoại, hoặc nút logo để về quản trị.

@step Thu gọn khi không cần
Bấm **Ẩn thanh** (dấu x) để thanh nhường chỗ; bấm nút logo tròn để mở lại.
:::

## Lưu ý

- Mục **Markdown** chỉ hiện khi bạn bật **Markdown cho AI** trong **Công cụ nâng cao** ở Hồ sơ của bạn, và loại nội dung đó có màn Cấu trúc (Trang, Docs, Phễu nội dung…).
- Trang xem trong khung điện thoại không có thanh (địa chỉ có `bk_frame=1`).
- Khi đang Xem như, thanh rút còn nút **Điện thoại** nhỏ ở góc.
- Nhà phát triển tắt cả thanh bằng bộ lọc `blueky_front_bar`.

## Tiếp theo

Thử [Xem như](cong-cu-trang-web-xem-nhu) để kiểm tra khách thấy gì. Muốn thêm bớt phần chữ trên thanh quản trị WordPress, xem [Mặc định an toàn và quản trị gọn](cong-cu-trang-web-an-toan-quan-tri).
