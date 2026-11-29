---
title: Dữ liệu app nhận được khi người dùng đăng nhập
nav_title: Dữ liệu app nhận
description: Danh sách đầy đủ các trường Blueky SSO gửi cho app theo từng phạm vi, nguồn dữ liệu, điều kiện để có và những gì không bao giờ được gửi.
---

Khi một người đăng nhập vào app, app nhận đúng các trường dưới đây và không hơn. Trang này dành cho chủ site muốn biết app thấy gì, và cho lập trình viên cần tra tên trường.

## Phạm vi (scope) quyết định dữ liệu

Phạm vi là nhóm quyền mà app xin lúc đăng nhập. Site chỉ gửi phần app xin và phần bạn đã bật ở [Chọn trang đăng nhập và dữ liệu gửi cho app](dang-nhap-sso-thiet-lap).

| Phạm vi | App nhận |
|---|---|
| `openid` | `sub`: mã tài khoản WordPress dạng chuỗi |
| `profile` | Tên, tên đăng nhập, ảnh; thêm hồ sơ cộng đồng nếu bật **Hồ sơ** |
| `email` | Email và cờ đã xác minh hay chưa |
| `roles` | Vai trò WordPress; thêm space, khoá học và tag nếu bật |
| `offline_access` | Cho phép app làm mới đăng nhập (30 ngày) mà không bắt đăng nhập lại |

## Các trường

| Trường | Nội dung | Điều kiện |
|---|---|---|
| `sub` | Mã tài khoản WordPress, ví dụ `"42"`. Dùng làm khoá nhận dạng người dùng, đừng dùng email | Luôn có |
| `name` | Tên hiển thị trong cộng đồng; không có thì tên WordPress | `profile` |
| `preferred_username` | Tên đăng nhập WordPress | `profile` |
| `picture` | Ảnh đại diện cộng đồng; không có thì ảnh Gravatar | `profile` |
| `email` | Email tài khoản WordPress | `email` |
| `email_verified` | `true` nếu người này đã đăng nhập Google hoặc đặt lại mật khẩu qua đúng email đó, hoặc bạn bật **Tin mọi email** | `email` |
| `roles` | Danh sách vai trò WordPress | `roles` |
| `spaces` | Các space đang tham gia và vai trò trong từng space (`member`, `moderator`, `admin`); chỉ thành viên đang hoạt động, chưa hết hạn, space đã xuất bản | `roles` và bật **Space** |
| `courses` | Các khoá học đang ghi danh và vai trò | `roles` và bật **Khoá học** |
| `tags` | Tag FluentCRM của liên hệ gắn tài khoản | `roles`, bật **Tag FluentCRM**, có FluentCRM |
| `community` | Tên người dùng, link hồ sơ, giới thiệu, dấu xác minh, điểm, cấp, huy hiệu, vai trò cộng đồng | `profile` và bật **Hồ sơ** |

Trường `community.level` là `null` nếu site chưa bật Bảng xếp hạng của FluentCommunity.

## Những gì không bao giờ gửi

Mật khẩu, số điện thoại, địa chỉ, đơn hàng, tin nhắn, bài viết và hoạt động của người dùng không nằm trong dữ liệu gửi cho app.

## Nơi app nhận dữ liệu

Dữ liệu có trong thẻ danh tính, trong địa chỉ `userinfo` và trong sự kiện webhook `updated`. Thẻ truy cập (access token) chỉ mang `sub`, `roles`, `spaces`, `courses` và `tags`, nên app kiểm chữ ký bằng JWKS là biết vai trò mà không hỏi lại site.

::: tip Vì sao email_verified không luôn là true
App thường tự nối tài khoản theo email đã xác minh. Nếu site báo "đã xác minh" cho email chưa kiểm, người lạ có thể đăng ký bằng email của nạn nhân rồi chiếm tài khoản của họ trong app. Xem phần **Tin mọi email** ở [Chọn trang đăng nhập và dữ liệu gửi cho app](dang-nhap-sso-thiet-lap).
:::

## Khi quyền của người dùng thay đổi

Đổi mật khẩu hoặc đổi, bỏ vai trò thì mọi lần làm mới đăng nhập của người đó bị thu hồi; thẻ truy cập đang dùng sống thêm tối đa 1 giờ. Muốn app biết ngay, dùng [webhook](dang-nhap-sso-webhook).

## Bước tiếp theo

Xem [Địa chỉ kết nối và khoá ký](dang-nhap-sso-ket-noi) để nối app, hoặc [Thêm và quản lý app được đăng nhập](dang-nhap-sso-ung-dung) để chọn ai được vào.
