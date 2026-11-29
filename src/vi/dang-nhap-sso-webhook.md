---
title: Báo cho app khi thành viên thay đổi bằng webhook
nav_title: Webhook
description: Đặt địa chỉ webhook cho app loại Máy chủ để site báo ngay khi thành viên đổi vai trò, space, khoá học, hồ sơ, bị khoá hoặc bị xoá, và gửi thử.
---

Webhook là cách site tự gọi app của bạn khi có thay đổi, để app cập nhật ngay thay vì chờ người dùng đăng nhập lần sau. Ví dụ một thành viên bị khoá thì app thu hồi phiên của họ trong vài giây.

## Khi nào site gửi

Site chỉ gửi cho những người đã từng đăng nhập vào app đó. Có bốn loại sự kiện:

| Sự kiện | Khi nào | Nội dung |
|---|---|---|
| `updated` | Vai trò, space, khoá học hoặc hồ sơ đổi | Dữ liệu mới của người đó, theo đúng phạm vi họ đã cho app lần trước |
| `blocked` | Người đó không còn được vào app (bị khoá, chờ duyệt, mất vai trò được phép) | Không có dữ liệu; site đã thu hồi lần làm mới đăng nhập của họ cho app này |
| `deleted` | Tài khoản bị xoá | Chỉ mã người dùng |
| `ping` | Bạn bấm **Gửi thử** | Sự kiện thử |

Site chỉ gửi khi dữ liệu thật sự khác lần trước. App trả mã 2xx là xong; nếu lỗi, lượt quét mỗi giờ sẽ gửi lại. Thay đổi không có tín hiệu riêng (ví dụ đổi vai trò trong space) cũng được lượt quét này bắt, mỗi lượt 300 người theo vòng.

## Cách dùng

::: steps
@step Nhập địa chỉ webhook
Trong form **Thêm app** hoặc **Sửa**, điền ô **Webhook** bằng địa chỉ `https://` mà app nhận sự kiện, ví dụ `https://app.example.com/api/sso-webhook`. Chỉ app loại **Máy chủ** dùng được.

@step Lưu
Bấm **Lưu app**. Địa chỉ không hợp lệ bị bỏ trống và site báo "Đã lưu, nhưng địa chỉ webhook không hợp lệ (dùng https://…) nên đã để trống."

@step Gửi thử
Ở dòng app, bấm **Gửi thử**. Site báo "Đã gửi thử. Kết quả ở danh sách app." và ghi mã kết quả cạnh app, ví dụ "200 · 1 phút trước". Màu đỏ hoặc chữ "lỗi" nghĩa là app chưa nhận được.

@step Xử lý sự kiện ở app
Nhờ lập trình viên kiểm chữ ký và xử lý theo loại sự kiện, như phần dưới.
:::

## Dành cho lập trình viên

Mỗi lần gửi là một yêu cầu POST với `Content-Type: application/jwt`, thân là một token JWT ký RS256 bằng khoá ở JWKS. Header có `typ: bk-event+jwt`; các trường gồm `iss`, `aud` (là Client ID của app), `iat`, `exp` (5 phút), `jti`, `sub`, `event` và `user` khi sự kiện là `updated`.

App nên kiểm chữ ký bằng JWKS, kiểm `aud`, kiểm `typ` đúng `bk-event+jwt` (để không nhận nhầm thẻ đăng nhập làm sự kiện), bỏ qua `jti` đã thấy để chống gửi lại, và khoá theo `sub` chứ không theo email.

::: note Địa chỉ nội bộ
Webhook tới địa chỉ công khai đi qua kiểm tra chặn địa chỉ mạng nội bộ. `http://localhost` chỉ dùng khi phát triển.
:::

Kết quả lần gửi gần nhất của từng app hiện trong bảng **App** ở [Thêm và quản lý app được đăng nhập](dang-nhap-sso-ung-dung).

## Bước tiếp theo

Xem dữ liệu nằm trong `user` ở [Dữ liệu app nhận được khi người dùng đăng nhập](dang-nhap-sso-du-lieu-app), hoặc quay lại [Địa chỉ kết nối và khoá ký](dang-nhap-sso-ket-noi) để lấy JWKS.
