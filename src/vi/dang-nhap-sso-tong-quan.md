---
title: Đăng nhập SSO là gì và bắt đầu từ đâu
nav_title: Tổng quan
description: Dùng tài khoản WordPress của site để đăng nhập vào các app riêng của bạn, kèm vai trò. Xem Blueky SSO làm được gì và đọc gì trước.
---

Blueky SSO cho phép thành viên đăng nhập một lần ở site WordPress của bạn rồi dùng cùng tài khoản đó ở các app riêng, ví dụ một app thành viên, một trang quản lý khoá học hay một app điện thoại. Site của bạn là nơi giữ tài khoản duy nhất, app không cần tự làm màn hình đăng ký hay lưu mật khẩu.

## SSO hoạt động thế nào

SSO là viết tắt của "single sign-on", nghĩa là đăng nhập một lần. Quy trình nhìn từ phía người dùng:

1. Người dùng bấm đăng nhập trong app của bạn.
2. App chuyển họ sang site WordPress. Nếu họ chưa đăng nhập, họ thấy trang đăng nhập của site (hoặc cổng cộng đồng, hoặc thẳng tới Google, tuỳ bạn chọn).
3. Đăng nhập xong, họ được đưa quay lại đúng app. App nhận tên, email và vai trò của họ, không nhận mật khẩu.

App của bạn phải do bạn (hoặc người làm web cho bạn) tự đăng ký ở site, nên người dùng không phải bấm màn hình "cho phép" nào.

::: note Cần FluentAuth
Blueky SSO đăng nhập Google và xác minh email qua plugin FluentAuth (cần WordPress 6.5 trở lên). Chưa cài FluentAuth thì SSO tạm dừng và trang cài đặt hiện việc **Cần FluentAuth** kèm nút **Cài**.
:::

## Khi nào nên dùng

- Bạn có một hoặc nhiều app riêng (không phải trang WordPress) và muốn cùng một bộ tài khoản.
- Bạn muốn app biết người dùng là ai, vai trò gì, đã vào space hay khoá học nào của cộng đồng.
- Bạn muốn app tự cập nhật khi quyền của người dùng đổi, ví dụ bị khoá hoặc hết hạn.

Nếu bạn chỉ có một site WordPress và không có app nào bên ngoài, bạn không cần addon này.

## Bắt đầu từ đâu

Trang cấu hình nằm ở **Blueky → Cài đặt**, thẻ **Blueky SSO**. Addon không có mục riêng trên thanh bên. Đọc theo thứ tự dưới đây là nhanh nhất.

::: cards 2
- [](dang-nhap-sso-bat-dau) {rocket} — Đi hết khối **Cần làm** để app đăng nhập được lần đầu.
- [](dang-nhap-sso-ung-dung) {users} — Thêm app, địa chỉ quay về, ai được đăng nhập, secret.
- [](dang-nhap-sso-thiet-lap) {settings} — Công tắc bật tắt, trang đăng nhập, dữ liệu cộng đồng.
- [](dang-nhap-sso-ket-noi) {link} — Địa chỉ cho lập trình viên dán vào app, khoá ký.
- [](dang-nhap-sso-du-lieu-app) {list} — Những trường app nhận được và điều kiện để có.
- [](dang-nhap-sso-webhook) {bell} — Báo cho app khi thành viên đổi vai trò, bị khoá hoặc bị xoá.
- [](dang-nhap-sso-su-co) {wrench} — Thông báo lỗi người dùng thấy và cách xử lý.
:::

## Ai làm phần nào

Chủ site làm phần trên trang quản trị: bật SSO, chọn trang đăng nhập, thêm app, chọn vai trò. Phần nối app (dán địa chỉ, lưu secret, kiểm token) thường do lập trình viên của app làm. Trang [Địa chỉ kết nối và khoá ký](dang-nhap-sso-ket-noi) giải thích từng thuật ngữ kỹ thuật bằng lời thường để hai bên nói chuyện được với nhau.
