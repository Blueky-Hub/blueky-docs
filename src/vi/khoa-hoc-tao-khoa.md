---
title: Tạo khoá học, học phần và bài đầu tiên
nav_title: Tạo khoá học
description: Tạo một khoá học, chia thành học phần (chặng) rồi viết bài học đầu tiên trong Block Editor, gắn bài vào đúng khoá và đặt thứ tự học.
---

Bạn sẽ có một khoá học với ít nhất một chặng và một bài hiển thị trên site. Làm theo các bước dưới đây mất khoảng mười lăm phút.

## Trước khi bắt đầu

::: note Điều kiện
Addon Blueky Course đã cài và có License Key hợp lệ (xem [Tổng quan Khoá học](khoa-hoc-tong-quan)). Bạn cần quyền sửa bài viết; trang cài đặt chung chỉ dành cho quản trị viên.
:::

Địa chỉ mặc định: trang khoá nằm dưới `/khoa-hoc/`, bài học dưới `/bai-hoc/`.

## Các bước

::: steps
@step Tạo khoá học
Vào **Blueky › Khóa học** rồi thêm khoá học mới (**Thêm khóa học**). Viết tiêu đề và phần giới thiệu như một trang thường. Ở khung **Cài đặt khóa** bạn điền số bản, người dẫn khoá và lời mời mua; các phần này có hướng dẫn riêng ở [Vạch đích và bản tin](khoa-hoc-ve-dich-ban-tin).

@step Tạo học phần
Mở **Học phần (module)** rồi bấm **Thêm học phần**. Điền **Khóa học**, **Số chặng**, **Mở ở cấp** và **Tên cấp**. Đặt tên theo kết quả người học có được, không theo chủ đề. Người học thấy học phần này là một **Chặng**.

@step Viết bài học
Vào **Bài học**, thêm bài mới. Chèn mẫu **Khung bài học** (nhóm mẫu **Khóa học**) để có sẵn các ô cố định. Điền chữ dưới mỗi tiêu đề, không đổi tiêu đề vì chúng đã khoá. Chi tiết từng ô ở [Các ô của bài học](khoa-hoc-cac-o-bai-hoc).

@step Gắn bài vào khoá và chặng
Ở khung **Khóa học** bên phải, chọn **Khóa học** (hoặc để **— Theo học phần —**) và nhập **Số phút học**. Chọn học phần của bài ở khung học phần. Thứ tự trong chặng là ô **Thứ tự** ở mục Thuộc tính của bài.

@step Xuất bản
Bấm xuất bản bài, rồi xuất bản khoá học.
:::

## Kiểm tra kết quả

Mở trang khoá ngoài site. Cuối trang có khối **Lộ trình** liệt kê các chặng và bài, kèm nút **Bắt đầu học**. Bấm vào một bài để xem khung bài và nút **Xong bài này**.

## Xử lý sự cố

- **Bài không hiện trong lộ trình**: kiểm tra bài đã xuất bản và đã gắn đúng khoá. Nếu site chỉ có một khoá học đã đăng, bài tự thuộc khoá đó.
- **Chặng không hiện**: học phần cần được gán **Khóa học**, trừ khi đó là khoá duy nhất trên site.
- **Báo trùng với một snippet**: addon báo một loại nội dung đã được plugin hoặc đoạn mã khác đăng ký. Tắt snippet cũ; nội dung của bạn vẫn còn.

## Bước tiếp theo

Xem cách người học lên cấp ở [Tiến độ và cấp độ](khoa-hoc-tien-do-cap-do), hoặc lập trang tra cứu ở [Trang Tài nguyên](khoa-hoc-tai-nguyen).
