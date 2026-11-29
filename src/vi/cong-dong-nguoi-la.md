---
title: Mời người lạ tham gia và đăng ký tài khoản
nav_title: Mời người lạ
description: Cài lời mời cho người chưa đăng nhập, tài khoản mới tự vào nhóm, khoá học, danh sách FluentCRM và một cổng đăng nhập duy nhất.
---

"Người lạ" là người xem cộng đồng khi chưa đăng nhập. Ba khối ở tab **Người lạ & bán khoá** của **Trải nghiệm** mời họ tham gia, còn tab **Người lạ và đăng ký** của **Gamify** quyết định tài khoản mới đi đâu sau khi đăng ký.

## Cách dùng

::: steps
@step Bật cụm Mời người lạ
Vào **Blueky › Cộng đồng › Trải nghiệm**, tab **Người lạ & bán khoá**, bật **Mời người lạ**. Điền **Trang đăng ký** và **Chữ nút Tham gia** ở tab **Chung**, thẻ **Tên, màu, trang chính**.

@step Đặt nội dung lời mời
Ở **Gamify**, tab **Người lạ và đăng ký**, mục **Người lạ xem cổng**: **Bình luận cho xem trước** (số bình luận đầu người lạ thấy, phần sau mờ dần), **Tiêu đề thẻ mời** (mặc định "Mới tới {tên cộng đồng}?") và **Mô tả thẻ mời**.

@step Cho tài khoản mới vào đúng nơi
Mục **Tài khoản mới**: **Người mới vào nhóm** và **Người mới vào khoá** (ID, cách nhau bằng dấu phẩy), **Danh sách FluentCRM** và **Thẻ FluentCRM** (ID). Thẻ có thể chạy chuỗi email chào mừng.

@step Chọn cách đăng nhập
Mục **Đăng nhập, trang nhúng**: **Popup Tham gia (Blocksy)**, **Một cổng đăng nhập**, **Trang quên mật khẩu**, **Sửa link trong menu theme**. Bấm **Lưu**.
:::

## Các khối

| Khối | Làm gì |
|:---|:---|
| Lời mời người lạ (**Mời người lạ**) | Nút Tham gia ở đầu trang, khối mời dưới bài, xem trước vài bình luận, hộp mời khi bấm tim, trả lời hoặc lưu |
| Người lạ ở trang nhúng, đăng ký | Trên trang của theme: nút Gmail có hướng dẫn khi mở trong Zalo, Facebook; thanh nút ghim; đầu trang cho người lạ ở trang nhúng. Tài khoản mới tự vào nhóm, khoá, FluentCRM như bạn cài |
| Trang giới thiệu tập trung | Ở Trang giới thiệu: người lạ không bị dẫn ra ngoài (link thành chữ đậm), tên người dẫn dắt mở thẻ ngắn có nút Tham gia, máy tính thu thanh bên |

## Một cổng đăng nhập

Bật **Một cổng đăng nhập** thì `wp-login.php` và form đăng ký có mật khẩu đều chuyển về trang đăng nhập của cộng đồng hoặc trang đăng ký. Quản trị viên vẫn dùng mật khẩu qua `wp-login.php?bk_wp=1`. **Sửa link trong menu theme** đổi link đăng nhập cộng đồng trong menu thành **Tham gia** (người lạ) hoặc **Vào cộng đồng** (thành viên).

::: caution Cần FluentAuth cho tài khoản mới
Việc tự vào nhóm, khoá học và FluentCRM chạy khi FluentAuth tạo tài khoản (nút Google) và khối **Người lạ ở trang nhúng, đăng ký** đang bật. Tài khoản tạo cách khác không chạy bước này.
:::

## Bước tiếp theo

Thêm lối bán khoá cho người lạ ở [Khoá trả phí](cong-dong-khoa-tra-phi), hoặc xem họ bấm vào đâu nhiều nhất ở [Hành trình](cong-dong-hanh-trinh).
