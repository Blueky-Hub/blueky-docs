---
title: Địa chỉ kết nối và khoá ký cho lập trình viên
nav_title: Địa chỉ kết nối
description: Giải thích Discovery, Issuer, JWKS, Client ID, secret và khoá ký của Blueky SSO bằng lời thường, để chủ site và lập trình viên nối app nhanh.
---

Khối **Kết nối** trên trang **Blueky SSO** là phần dành cho người nối app. Chủ site chỉ cần sao chép các địa chỉ ở đây đưa cho lập trình viên. Trang này giải thích từng thuật ngữ đó để hai bên hiểu nhau.

## Các thuật ngữ

Blueky SSO dùng chuẩn OpenID Connect (viết tắt OIDC), chuẩn đăng nhập mà hầu hết thư viện đăng nhập hiểu sẵn. Thư viện chỉ cần ba thứ: địa chỉ Discovery, Client ID và secret.

| Thuật ngữ | Nghĩa thường | Lấy ở đâu |
|---|---|---|
| **Discovery** | Một địa chỉ "tự giới thiệu" của site. Thư viện đọc nó để biết mọi địa chỉ khác (đăng nhập, lấy token, khoá) | Khối **Kết nối**, có nút **Sao chép**. Có dạng `https://site-cua-ban/.well-known/openid-configuration` |
| **Issuer** | Tên của nơi cấp thẻ đăng nhập, chính là địa chỉ gốc của site | Hiện trong biểu tượng **?** của khối **Kết nối** |
| **JWKS** | Nơi công khai chứa khoá để app kiểm thẻ đăng nhập có thật do site cấp, không bị làm giả | Khối **Kết nối**, có nút **Sao chép** |
| **Client ID** | Mã nhận dạng một app | Cột **Client ID** của bảng **App** |
| **Secret** | Mật khẩu của app loại **Máy chủ** | Hiện một lần khi thêm app hoặc bấm **Secret mới** |
| **PKCE** | Bước bảo vệ cho app loại **Trình duyệt**, vì app đó không giữ được secret | Thư viện tự làm |
| **Khoá ký** | Khoá mà site dùng để ký thẻ đăng nhập | Dòng "Khoá ký … · ngày tạo" trong khối **Kết nối** |

## Cách nối một app

::: steps
@step Thêm app ở site
Làm theo [Thêm và quản lý app được đăng nhập](dang-nhap-sso-ung-dung) để có Client ID và, với app **Máy chủ**, secret.

@step Cấu hình thư viện đăng nhập của app
Dán địa chỉ **Discovery**, **Client ID** và secret vào thư viện OIDC mà app đang dùng. Địa chỉ quay về trong app phải trùng với địa chỉ đã đăng ký ở site.

@step Xin đủ quyền dữ liệu
Khi đăng nhập, app yêu cầu các phạm vi (scope) `openid profile email roles`. Xem từng phạm vi cho ra gì ở [Dữ liệu app nhận được khi người dùng đăng nhập](dang-nhap-sso-du-lieu-app).

@step Kiểm thẻ đăng nhập bằng JWKS
App kiểm chữ ký của thẻ bằng địa chỉ **JWKS**, nên không cần gọi về WordPress ở mỗi lần dùng.
:::

## Khoá ký

Dòng "Khoá ký" cho biết mã và ngày tạo khoá hiện tại. Nút **Tạo khoá mới** tạo khoá khác; site hỏi "Đổi khoá ký?" và báo "Đã đổi khoá ký." sau khi xong. Khoá cũ vẫn kiểm được tới khi thẻ ký bằng nó hết hạn, nên người đang đăng nhập không bị đá ra. App nào lưu đệm khoá phải tải lại JWKS.

Khoá được tạo lần đầu tự động bằng OpenSSL của PHP. Nếu máy chủ không tạo được, khối **Cần làm** báo **Chưa có khoá ký**.

## Thời hạn và địa chỉ endpoint

| Mục | Giá trị |
|---|---|
| Mã đăng nhập tạm | Dùng được một lần, sống 120 giây |
| Token (thẻ) đăng nhập | Sống 1 giờ |
| Làm mới đăng nhập | Chỉ khi app xin `offline_access`; sống 30 ngày, mỗi lần dùng được cấp cái mới |
| Đăng nhập sai liên tiếp | Từ một IP quá 30 lần lỗi trong 5 phút thì site tạm trả lỗi 429 (kèm `Retry-After`) tới hết 5 phút; lượt thành công không bị tính |
| Đăng xuất | `/wp-json/blueky-sso/v1/logout`: chỉ đăng xuất WordPress khi app đưa đúng thẻ danh tính của người đang đăng nhập |

Các địa chỉ chính nằm dưới `/wp-json/blueky-sso/v1/` (đăng nhập, token, userinfo, jwks) và Discovery ở `/.well-known/openid-configuration`; thư viện OIDC tự đọc chúng từ Discovery.

::: caution Cache trang và Cloudflare
Nếu site chạy sau cache trang hoặc Cloudflare, hãy loại `/wp-json/blueky-sso/` và `/.well-known/openid-configuration` khỏi cache. Site đã gửi sẵn chỉ dẫn không lưu đệm, riêng JWKS được lưu 1 giờ.
:::

## Xuất và xoá dữ liệu cá nhân

Dữ liệu SSO lưu theo tài khoản (danh sách app đã đăng nhập, mã làm mới) có trong công cụ **Xuất dữ liệu cá nhân** và **Xóa dữ liệu cá nhân** của WordPress, mục **Blueky SSO**. Xoá dữ liệu cũng thu hồi các token còn hạn của người đó, nên họ bị ngắt khỏi mọi app.

## Bước tiếp theo

Đọc [Dữ liệu app nhận được khi người dùng đăng nhập](dang-nhap-sso-du-lieu-app) để biết app thấy gì, và [webhook](dang-nhap-sso-webhook) để app đồng bộ khi dữ liệu đổi.
