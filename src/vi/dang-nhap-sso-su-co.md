---
title: Sửa lỗi khi đăng nhập SSO không chạy
nav_title: Sửa lỗi SSO
description: Các thông báo người dùng có thể thấy khi đăng nhập vào app qua Blueky SSO, nguyên nhân thường gặp và cách xử lý từng trường hợp.
---

Trang này gom các tình huống đăng nhập không thành công và cách sửa. Nếu chưa chắc nguyên nhân, mở trang **Blueky SSO** trước: khối **Cần làm** thường đã chỉ ra việc còn thiếu (xem [Cho app đăng nhập được bằng tài khoản site](dang-nhap-sso-bat-dau)).

## "Đăng nhập một lần đang tắt trên site này."

Nguyên nhân: ô **Cho app đăng nhập** chưa được đánh dấu, hoặc chưa cài FluentAuth.

1. Vào **Blueky → Cài đặt → Blueky SSO**, mục **Thiết lập**.
2. Đánh dấu **Cho app đăng nhập** và bấm **Lưu**.
3. Nếu khối **Cần làm** báo **Cần FluentAuth**, bấm **Cài** và kích hoạt plugin.

Kiểm lại: thử đăng nhập từ app một lần nữa.

## "Không nhận ra app này. Quay lại app và thử lại."

Nguyên nhân: Client ID app gửi lên không có trong bảng **App**, có thể do app dùng nhầm Client ID hoặc app đã bị **Xoá**.

1. Mở bảng **App** và so cột **Client ID** với giá trị trong cấu hình app.
2. Sửa Client ID trong app, hoặc thêm lại app nếu đã lỡ xoá.

## "App này chưa được cài để đưa bạn quay về địa chỉ đó. Liên hệ chủ app."

Nguyên nhân: địa chỉ quay về app dùng không trùng với địa chỉ đã đăng ký. Chỉ cần lệch một ký tự (thiếu dấu `/`, `http` thay vì `https`, khác tên miền) là site từ chối.

1. Bấm **Sửa** ở dòng của app.
2. Thêm đúng địa chỉ quay về mà app dùng vào ô **Địa chỉ quay về**, mỗi dòng một địa chỉ.
3. Bấm **Lưu app**.

Nếu dòng app có nhãn **Chưa có địa chỉ quay về**, đây chính là nguyên nhân.

## "Không đăng nhập được" kèm nút quay lại

Đây là trang lỗi chung: "Quay lại app và thử lại. Nếu vẫn lỗi, liên hệ chủ site." Nút quay lại ghi "Về" kèm tên site. Với người dùng, thử lại một lần; với chủ site, xem các mục khác trong trang này.

## Người dùng bị đưa về trang đăng nhập sai

Nguyên nhân: lựa chọn **Trang đăng nhập** chưa đúng ý bạn. Đổi ở mục **Thiết lập** theo bảng ở [Chọn trang đăng nhập và dữ liệu gửi cho app](dang-nhap-sso-thiet-lap). Người dùng mở app trong Zalo, Facebook, Messenger, Instagram, TikTok hay Line sẽ không thấy được Google dù bạn chọn **Thẳng tới Google**: Google chặn ở các trình duyệt đó, nên họ được đưa tới trang đăng nhập thường.

## Báo "Bạn chưa có quyền làm việc này."

Nguyên nhân: tài khoản đang dùng trang **Blueky SSO** không phải quản trị viên. Chỉ người có quyền quản lý cài đặt site mới mở và sửa được trang này.

## App thấy email nhưng báo chưa xác minh

Nguyên nhân: người dùng chưa đăng nhập Google hoặc đặt lại mật khẩu qua email, và bạn chưa bật **Tin mọi email**. Đây là chủ ý để chống chiếm tài khoản. Đọc kỹ rủi ro trước khi bật ở [Chọn trang đăng nhập và dữ liệu gửi cho app](dang-nhap-sso-thiet-lap).

## Webhook báo lỗi

Mã khác 2xx hoặc chữ "lỗi" cạnh app nghĩa là app không nhận được sự kiện. Kiểm tra địa chỉ webhook còn đúng, app đang chạy và trả mã 2xx. Site sẽ tự gửi lại trong lượt quét kế tiếp mỗi giờ. Chi tiết ở [Báo cho app khi thành viên thay đổi bằng webhook](dang-nhap-sso-webhook).

## Lỗi giao thức bằng tiếng Anh

Lỗi theo chuẩn OIDC (`error`, `error_description` như `invalid_request` hay `access_denied`) được trả thẳng cho app bằng tiếng Anh theo chuẩn, dành cho lập trình viên và không hiện cho người dùng thường.

## Cần thêm trợ giúp

Khi liên hệ người hỗ trợ, nói rõ: app nào (tên trong bảng **App**), thông báo chính xác người dùng thấy, và khối **Cần làm** đang hiện việc gì.
