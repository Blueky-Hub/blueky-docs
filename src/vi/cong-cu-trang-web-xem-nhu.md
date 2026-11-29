---
title: Xem trang như khách chưa đăng nhập
nav_title: Xem như khách
description: Dùng nút Xem như để thấy trang đúng như người lạ chưa đăng nhập ngay trong tab đang mở, không cần cửa sổ ẩn danh, rồi bấm Quay lại để về.
---

**Xem như** cho quản trị viên thấy trang ngoài site đúng như một khách chưa đăng nhập, ngay trong tab đang mở. Bạn không cần mở cửa sổ ẩn danh, và vẫn chia sẻ được màn hình điện thoại (cửa sổ ẩn danh thì không).

## Cách dùng

::: steps
@step Mở trang cần kiểm tra
Đăng nhập bằng tài khoản quản trị viên và mở trang ngoài site. Thanh Blueky hiện ở đáy trang.

@step Bấm Người lạ
Ở nhóm **Xem như**, bấm **Người lạ** (trên màn hẹp, mở menu **Quản trị** rồi chọn **Người lạ**). Trang tải lại ngay như chưa đăng nhập.

@step Kiểm tra
Trang không có thanh quản trị. Giữa đáy trang hiện chip **Đang xem như Người lạ** kèm nút **Quay lại**.

@step Quay lại
Bấm **Quay lại**. Bạn về đúng trang vừa xem, với tư cách quản trị viên.
:::

## Khi đang Xem như

- Trang được dựng như khi chưa đăng nhập và **không đi qua bộ nhớ đệm trang**, nên bạn luôn thấy bản mới nhất và không làm bẩn bộ nhớ đệm.
- **Số liệu của khung Live chat (Blueky Support) không đếm** lượt xem này.
- Màn quản trị (`wp-admin`), `admin-post.php` và các lời gọi AJAX hoặc REST xuất phát từ màn quản trị vẫn chạy với tư cách quản trị viên, nên bạn không bị khoá khỏi hệ thống.
- Chế độ hết hạn sau 8 giờ, hoặc khi bạn đăng xuất.

## Những điều cần biết

::: tip Chỉ quản trị viên
Nút chỉ hiện với người có quyền quản trị (`manage_options`). Người khác mở liên kết sẽ thấy "Chỉ quản trị viên dùng được Xem như."
:::

Nếu site có addon Blueky Community, nhóm **Xem như** có thêm nút **Thành viên**, và Community lo luôn cả chế độ **Người lạ**; bản trong plugin chính nhường lại. Chế độ dùng chung một cookie nên bạn chuyển qua lại thoải mái.

## Tiếp theo

Nút Xem như nằm trên [Thanh Blueky ngoài trang web](cong-cu-trang-web-thanh-blueky). Kiểm tra bài còn nháp thì dùng [link xem trước](cong-cu-trang-web-xuat-ban) để gửi khách.
