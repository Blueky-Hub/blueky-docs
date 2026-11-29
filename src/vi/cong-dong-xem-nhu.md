---
title: Xem như thành viên hoặc người lạ
nav_title: Xem như thành viên
description: Quản trị viên xem cổng cộng đồng đúng như thành viên (chọn cấp độ, thẻ, space) hoặc người chưa đăng nhập thấy, không phải đăng xuất.
---

**Xem như** cho quản trị viên xem cổng cộng đồng đúng như người khác thấy mà không phải đăng xuất. Chỉ quản trị viên dùng được. Ở wp-admin bạn vẫn là quản trị viên.

## Cách dùng

::: steps
@step Vào chế độ Xem như
Trong cổng, bấm logo Blueky ở chân sidebar rồi chọn **Thành viên** (**Chọn cấp độ và thẻ**) hoặc **Người lạ** (**Chưa đăng nhập**). Ngoài cổng, dùng mục **Xem như** trên thanh quản trị WordPress, gồm **Thành viên** và **Người lạ (chưa đăng nhập)**.

@step Chọn vai, cấp độ và thẻ
Thanh **Đang xem như** nổi giữa đáy màn hình có nút **Thành viên** và **Người lạ**. Khi là Thành viên, chọn **Cấp độ**, rồi mở **Mở khoá** để tick thẻ, nhóm và khoá học. Bấm **Áp dụng**.

@step Làm lại khi cần
Nút **Làm lại** đưa tài khoản xem thử về cấp độ và thẻ mặc định (có hộp xác nhận), kết quả hiện dạng "Đã về mặc định: … nhóm, … khoá, … điểm, … bài".

@step Thoát
Bấm nút đóng trên thanh hoặc **Thoát Xem như** ở dòng nhắc trong wp-admin, hay **Về quản trị** ở popup để về Dashboard Blueky.
:::

## Hai chế độ

| Chế độ | Bạn thấy gì |
|:---|:---|
| Thành viên | Cổng chạy như một "tài khoản xem thử" do addon tạo, mỗi quản trị viên một tài khoản riêng |
| Người lạ | Mọi trang ngoài wp-admin chạy như chưa đăng nhập |

Tài khoản xem thử có vai trò subscriber, không đăng nhập được, ẩn khỏi danh bạ, danh sách thành viên, gợi ý @, bảng xếp hạng và số liệu. Cấp độ đặt bằng cách ghim điểm của hồ sơ bằng mức điểm tối thiểu của cấp đó; thẻ là thẻ thật gắn cho tài khoản này; space theo thẻ được thêm thẳng, không bắn thông báo. Addon không bao giờ đổi dữ liệu của thành viên thật và không gửi thư tới địa chỉ của tài khoản xem thử.

## Giới hạn an toàn

- Chế độ hết hạn sau 8 giờ, hoặc tự thoát sau 30 phút không thao tác.
- wp-admin, `admin-post.php` và mọi AJAX, REST gọi từ một trang wp-admin đang mở vẫn chạy như quản trị viên.
- Trang ở chế độ xem không vào bộ nhớ đệm.
- Mở một tab khác đang Xem như thì tab này hiện nhãn "Tab khác đang Xem như".

::: tip Ghi chú ngay trên trang
Trang **Hành trình** có tab **Ghi chú** để xem các ghi chú để lại khi đang Xem như. Xem [Hành trình](cong-dong-hanh-trinh).
:::

## Bước tiếp theo

Dùng Xem như để kiểm tra [Thẻ thành viên](cong-dong-the-thanh-vien) và [Gamify và cấp độ](cong-dong-cap-do).
