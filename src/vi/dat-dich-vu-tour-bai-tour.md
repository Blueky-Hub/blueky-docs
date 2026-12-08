---
title: Bài tour và nội dung trang tour
nav_title: Bài tour
description: Tạo mỗi tour một bài, điền giới thiệu, lịch trình, mục bao gồm và hỏi đáp để Blueky tự dựng trang tour kèm form đặt tour ở cột bên phải.
---

Mỗi tour là một bài trong mục **Tour**. Bạn điền các ô có cấu trúc (giới thiệu, thông tin nhanh, lịch trình, mục bao gồm, ảnh và hỏi đáp) thì Blueky tự dựng trang tour, không cần viết khối; form đặt tour hiện ở cột bên phải.

## Mở danh sách Tour

Mục **Tour** nằm ở thanh bên Blueky, nhóm **Hệ thống nội dung**, gom cùng mục **Bài viết**. Nút thêm trên thanh trên mở trình soạn thảo cho một tour mới. Mục chỉ có khi loại **Tour** đang bật trong [Cài đặt đặt chỗ](dat-dich-vu-loai-dat-cho).

Nếu site đã có loại bài `tour` (ví dụ tạo bằng ACF), Blueky dùng loại bài đó; chưa có thì addon tự tạo.

## Cách dùng

::: steps
@step Mỗi tour một bài
Bấm nút thêm trên thanh trên để mở trình soạn thảo cho tour mới.

@step Nhập giá
Trong bài tour, điền giá theo số khách, giá trẻ em và dịch vụ thêm; form đặt tour dùng các giá này. Xem [Giá, ngày, điểm đón và dịch vụ thêm](dat-dich-vu-tour-gia).

@step Giờ khởi hành và điểm đón
Thêm giờ khởi hành và điểm đón để khách chọn khi đặt.

@step Thanh toán thêm
Tuỳ chọn thanh toán bật ở Cài đặt đặt chỗ (cọc cố định, giá theo mùa, phụ thu…) có tab riêng trong bảng giá.

@step Đăng
Form đặt tour hiện trên trang tour khi bài đã đăng.
:::

::: tip Muốn đổi ô nhập?
Vào **Cài đặt đặt chỗ → Trường nhập của Tour → Sửa trong ACF**. Xem [Trường nhập của Tour](dat-dich-vu-tour-truong-nhap).
:::

## Hộp nội dung tour

Hộp **Blueky: tour details** nằm ngay dưới tiêu đề bài, gồm năm tab. Nội dung bạn soạn thêm trong trình soạn thảo hiện sau phần này.

| Tab | Ô nhập |
|---|---|
| **Tổng quan** | **Giới thiệu** (vài câu mở đầu, xuống dòng là đoạn mới), **Điểm nổi bật** (mỗi dòng một ý) |
| **Thông tin nhanh** | **Thời lượng**, **Độ khó** (Easy, Moderate, Challenging, Hard), **Số khách**, **Giờ khởi hành**, **Ngôn ngữ**, **Điểm hẹn**, **Link bản đồ** |
| **Lịch trình** | **Lịch trình**: mỗi chặng có **Giờ**, **Tiêu đề**, **Mô tả** |
| **Bao gồm** | **Đã bao gồm**, **Không bao gồm**, **Cần mang theo** (mỗi dòng một ý) |
| **Ảnh & hỏi đáp** | **Bộ ảnh**, **Hỏi đáp** (câu hỏi và trả lời) |

Không có ACF PRO thì ba ô sau là ô nhập từng dòng: **Lịch trình** mỗi dòng `Giờ | Tiêu đề | Mô tả`, **Hỏi đáp** mỗi dòng `Câu hỏi | Trả lời`, **Bộ ảnh** là danh sách ID ảnh cách nhau dấu phẩy.

Các dòng **Hỏi đáp** có cả câu hỏi và câu trả lời cũng được khai thành dữ liệu câu hỏi thường gặp cho Google (tối đa 10 cặp). Tour đặt mật khẩu thì không khai.

## Trang tour hiện thế nào

Trên trang tour, nội dung dựng từ các ô nằm bên trái, form **Đặt tour này** nằm bên phải và dính theo khi cuộn. Trên điện thoại hai phần xếp dọc.

Với site có WooCommerce, bài tour (loại bài riêng) cần gắn một sản phẩm tour để hiện form: chọn ở hộp **Blueky: booking form**, ô **Form đặt tour** ở cột phải. Để trống thì không hiện form. Có thể thay bằng shortcode `[bk_booking product="ID"]` đặt trong nội dung bài. Xem [Form đặt tour của khách](dat-dich-vu-tour-form). Site không có WooCommerce thì không cần chọn gì: giá nằm ngay trên bài tour.

::: note Tên hộp chưa có bản tiếng Anh
Tên hộp, tab và nhãn ô nhập của Tour hiển thị bằng tiếng Việt trong trình soạn thảo, kể cả khi site dùng tiếng Anh.
:::

Tiếp theo, nhập giá ở [Giá, ngày, điểm đón và dịch vụ thêm](dat-dich-vu-tour-gia).
