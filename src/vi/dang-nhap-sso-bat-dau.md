---
title: Cho app đăng nhập được bằng tài khoản site
nav_title: Bắt đầu
description: Làm theo khối Cần làm của Blueky SSO để cài FluentAuth, bật đăng nhập một lần, thêm app đầu tiên và kiểm tra app đã đăng nhập được.
---

Trang **Blueky SSO** có sẵn một danh sách việc còn thiếu. Làm hết danh sách đó là app của bạn đăng nhập được; thường mất khoảng mười phút nếu bạn đã có địa chỉ của app.

## Mở trang Blueky SSO

Vào **Blueky → Cài đặt**, bấm thẻ **Blueky SSO**. Đầu trang có một câu mô tả và, nếu còn việc chưa xong, khối **Cần làm để app đăng nhập được (số việc)**. Mỗi việc có tên, một dòng giải thích cách sửa và thường có nút làm ngay. Khi mọi việc xong, khối này biến mất.

## Cách dùng

::: steps
@step Cài FluentAuth
Nếu khối báo **Cần FluentAuth**, bấm **Cài**, cài và kích hoạt plugin FluentAuth. Tới lúc đó SSO tạm dừng.

@step Bật đăng nhập một lần
Nếu khối báo **Đăng nhập một lần đang tắt**, bấm **Bật** để nhảy tới mục **Thiết lập**, đánh dấu **Cho app đăng nhập** rồi bấm **Lưu**. Chi tiết ở [Chọn trang đăng nhập và dữ liệu gửi cho app](dang-nhap-sso-thiet-lap).

@step Thêm app đầu tiên
Bấm **Thêm app** (hoặc dùng form **App mới** nếu chưa có app nào). Nhập **Tên**, **Địa chỉ quay về**, chọn **Ai được đăng nhập** và **Loại app**, rồi bấm **Thêm app**. Từng ô được giải thích ở [Thêm và quản lý app được đăng nhập](dang-nhap-sso-ung-dung).

@step Lưu secret
Với app loại **Máy chủ**, site hiện secret của app ngay sau khi thêm, kèm nhãn **chỉ hiện một lần**. Bấm **Sao chép** và lưu vào nơi an toàn của app trước khi rời trang.

@step Đưa địa chỉ cho app
Sao chép **Discovery**, **JWKS** và **Client ID** ở khối **Kết nối** và danh sách app, rồi đưa cho người nối app. Xem [Địa chỉ kết nối và khoá ký](dang-nhap-sso-ket-noi).
:::

## Các việc trong khối Cần làm

| Việc báo | Ý nghĩa | Cách xử lý |
|---|---|---|
| Cần FluentAuth | Chưa có FluentAuth, đăng nhập Google và xác minh email chưa chạy | Nút **Cài** |
| Đăng nhập Google đang tắt | Bạn chọn trang đăng nhập **Thẳng tới Google** nhưng FluentAuth đang tắt Google; trong lúc đó người dùng vào trang đăng nhập thường | Nút **FluentAuth** để bật Google |
| Đăng nhập một lần đang tắt | App chưa đăng nhập được cho ai | Nút **Bật** |
| Chưa có khoá ký | PHP của máy chủ không tạo được khoá | Nhờ hosting bật OpenSSL; không có nút |
| Đường dẫn đang ở kiểu mặc định | App không tìm được địa chỉ đăng nhập | Nút **Đường dẫn tĩnh**, chọn kiểu bất kỳ trừ Mặc định |
| Site chưa chạy HTTPS | App chỉ tin máy chủ đăng nhập chạy https | Nút **Địa chỉ site**, đổi sang `https://` |
| Thiếu trang đăng nhập | Bạn chọn **Trang khác** nhưng chưa nhập địa chỉ | Nút **Nhập** |
| Chưa app nào có địa chỉ quay về / Chưa có app nào | Chưa có app nào đăng nhập được | Nút **Thêm app** |

::: tip Site thử trên máy
Khi site chạy ở `localhost`, `127.0.0.1` hoặc tên miền kết thúc bằng `.test`, `.local`, `.localhost` thì việc **Site chưa chạy HTTPS** không bị báo.
:::

## Kiểm tra app đã đăng nhập được

Mở app, bấm đăng nhập. Nếu mọi thứ đúng, bạn được chuyển sang site, đăng nhập (hoặc đi thẳng nếu đã đăng nhập) rồi quay lại app với tên của bạn. Gặp trang lỗi hay bị đưa về sai chỗ thì xem [Sửa lỗi khi đăng nhập SSO không chạy](dang-nhap-sso-su-co).

## Bước tiếp theo

Chọn app nào được vào và dữ liệu nào đi kèm ở [Thêm và quản lý app được đăng nhập](dang-nhap-sso-ung-dung), hoặc xem lại toàn cảnh ở [Đăng nhập SSO là gì và bắt đầu từ đâu](dang-nhap-sso-tong-quan).
