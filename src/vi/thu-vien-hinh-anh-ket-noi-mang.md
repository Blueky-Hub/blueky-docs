---
title: Kết nối TikTok, Facebook, Instagram vào Thư viện
nav_title: Kết nối mạng xã hội
description: Cho site đọc video và Reel của chính bạn trên TikTok, Facebook và Instagram qua ứng dụng nhà phát triển, để tab Video tự cập nhật.
---

TikTok, Facebook và Instagram không có danh sách video công khai như YouTube. Muốn tab **Video** tự lấy video và Reel của bạn, bạn đăng nhập một lần và cho site quyền đọc. Phần này chỉ dành cho quản trị viên và chỉ dùng cho tài khoản bạn sở hữu hoặc quản lý.

## Trước khi bắt đầu

- Site chạy bằng https.
- Mỗi nền tảng cần một ứng dụng nhà phát triển riêng của bạn.
  - **TikTok**: tạo ứng dụng ở developers.tiktok.com có Login Kit và Display API, với quyền `user.info.basic` và `video.list`.
  - **Meta**: tạo ứng dụng ở developers.facebook.com có Facebook Login, với quyền `pages_show_list`, `pages_read_engagement`, `instagram_basic` và `business_management`.
- Instagram phải là tài khoản doanh nghiệp hoặc nhà sáng tạo, gắn với một Trang Facebook.

## Cách kết nối

::: steps
@step Mở hộp Thêm link video
Ở tab **Video** bấm **Thêm link video**. Cuộn tới khung **Kết nối tài khoản**.

@step Nhập khoá ứng dụng
Mở mục **Khoá ứng dụng**. Với TikTok điền **Client key** và **Client secret**; với Meta điền **App ID** và **App secret**. Dán giá trị **Redirect URI** hiện ở mỗi khung vào cấu hình ứng dụng trên trang nhà phát triển. Bấm **Lưu**. Để trống ô bí mật nghĩa là giữ khoá bí mật đã lưu.

@step Bấm kết nối
Bấm **Kết nối TikTok** hoặc **Kết nối Facebook & Instagram**. Chưa nhập khoá thì Blueky nhắc **Nhập khoá ứng dụng trước (mục Khoá ứng dụng bên dưới).**

@step Đăng nhập và cho phép
Bạn được chuyển sang trang đăng nhập của nền tảng. Một lần đăng nhập Meta thêm mọi Trang bạn quản lý cùng tài khoản Instagram gắn với Trang đó.

@step Kiểm tra kết quả
Quay về Thư viện, thông báo hiện **Đã kết nối n tài khoản, thêm m video.** Mỗi tài khoản trở thành một chip lọc trong tab Video.
:::

## Sau khi kết nối

Video và Reel của tài khoản được đồng bộ định kỳ cùng lịch với các kênh YouTube. Bạn bấm dấu ba chấm cạnh chip tài khoản để **Đồng bộ ngay** hoặc gỡ tài khoản, như với kênh YouTube (xem [Thư viện video](thu-vien-hinh-anh-video)). Mã truy cập được lưu mã hoá, và ảnh bìa TikTok, Instagram (vốn có hạn dùng) được tải về site.

## Khi gặp lỗi

| Thông báo | Cách xử lý |
|---|---|
| Phiên kết nối đã hết hạn. Thử lại. | Bấm kết nối lại từ đầu |
| Đã huỷ kết nối. | Bạn đã bấm huỷ ở trang của nền tảng; kết nối lại nếu muốn |
| Đăng nhập TikTok đã hết hạn. Kết nối lại. | Bấm **Kết nối TikTok** để cấp quyền mới |
| Tài khoản này không quản lý Trang Facebook nào. | Dùng tài khoản Facebook có quản lý ít nhất một Trang |
| Dịch vụ trả lỗi (HTTP n). Thử lại sau. | Chờ vài phút rồi thử lại |

Nếu vẫn lỗi, kiểm tra lại Redirect URI trong ứng dụng đã dán đúng, và ứng dụng đã có đủ các quyền nêu ở phần "Trước khi bắt đầu".

## Bước tiếp theo

Xem video đã về ở [Thư viện video](thu-vien-hinh-anh-video), hoặc quay lại [Tổng quan](thu-vien-hinh-anh-tong-quan) của nhóm.
