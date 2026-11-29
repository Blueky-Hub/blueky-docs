---
title: Chọn trang đăng nhập và dữ liệu gửi cho app
nav_title: Trang đăng nhập
description: Bật tắt đăng nhập một lần, quyết định có tin mọi email không, chọn trang đăng nhập và chọn dữ liệu cộng đồng gửi cho app trong mục Thiết lập.
---

Mục **Thiết lập** trên trang **Blueky SSO** chứa các lựa chọn chung cho mọi app. Sửa xong, bấm **Lưu** ở cuối mục.

## Cách dùng

::: steps
@step Bật hoặc tắt
Đánh dấu **Cho app đăng nhập** để app đăng nhập được. Bỏ đánh dấu là tạm ngưng toàn bộ: app báo "Đăng nhập một lần đang tắt trên site này."

@step Quyết định có tin mọi email không
Để nguyên **Tin mọi email** (không đánh dấu) trừ khi bạn chắc chắn về điều kiện ở mục dưới.

@step Chọn trang đăng nhập
Trong ô **Trang đăng nhập**, chọn nơi người chưa đăng nhập được đưa tới. Chọn **Trang khác** thì nhập thêm địa chỉ.

@step Chọn dữ liệu cộng đồng
Nếu site có FluentCommunity, đánh dấu hoặc bỏ đánh dấu từng loại dữ liệu gửi cho app. Rồi bấm **Lưu**.
:::

## Tin mọi email

Nhiều app tự nối hai tài khoản nếu thấy cùng một email đã xác minh. Vì vậy site chỉ báo email là "đã xác minh" khi người đó thật sự chứng minh được email: đăng nhập bằng Google hoặc đặt lại mật khẩu qua email, với đúng địa chỉ đang dùng. Đổi email thì dấu xác minh mất.

**Tin mọi email** bỏ qua bước chứng minh đó: mọi email đều được báo là đã xác minh.

::: danger Chỉ bật khi mọi cách đăng ký đều đã kiểm email
Nếu site còn cách đăng ký không kiểm email, người lạ có thể đăng ký bằng email của người khác rồi chiếm tài khoản của họ trong app. Không chắc thì để tắt.
:::

## Trang đăng nhập

Người chưa đăng nhập được đưa tới trang này rồi quay lại app sau khi xong.

| Lựa chọn | Người dùng thấy |
|---|---|
| **Tự động (cộng đồng)** hoặc **Tự động (WordPress)** | Cổng cộng đồng FluentCommunity nếu site có, nếu không thì trang đăng nhập WordPress |
| **Thẳng tới Google** | Bỏ qua trang đăng nhập, sang thẳng Google qua FluentAuth. Chỉ hiện khi có FluentAuth |
| **Cộng đồng** | Trang đăng nhập của cổng cộng đồng (chỉ hiện khi có FluentCommunity) |
| **WordPress** | Trang đăng nhập WordPress |
| **Trang khác** | Một trang của chính site bạn, nhập vào ô địa chỉ; ví dụ `/dang-nhap/` |

Với **Thẳng tới Google**: trong trình duyệt tích hợp của Zalo, Facebook, Messenger, Instagram, TikTok hay Line, Google chặn đăng nhập, nên người dùng được đưa tới trang đăng nhập tự động thay vì Google. Nếu FluentAuth đang tắt Google, khối **Cần làm** báo **Đăng nhập Google đang tắt**.

Chỉ nhận địa chỉ thuộc cùng site. Biểu tượng **?** cạnh nhãn hiện địa chỉ đang dùng.

## Dữ liệu cộng đồng cho app

Mục này chỉ hiện khi FluentCommunity đang chạy. Mọi lựa chọn bật sẵn ở site mới; bỏ đánh dấu để ngừng gửi.

| Lựa chọn | Gửi cho app |
|---|---|
| **Space** | Các space người dùng đang tham gia và vai trò trong đó |
| **Khoá học** | Các khoá học đang ghi danh |
| **Hồ sơ** | Tên người dùng cộng đồng, link hồ sơ, giới thiệu, điểm, cấp, huy hiệu, vai trò cộng đồng |
| **Tag FluentCRM** | Các tag của liên hệ gắn tài khoản; chỉ hiện khi có FluentCRM |
| **Chặn người bị khoá** | Người bị khoá hoặc chờ duyệt trong cộng đồng không đăng nhập được vào app |

Thành viên hết hạn không được gửi. Space, khoá học và tag đi cùng quyền `roles` của app; hồ sơ đi cùng `profile`. Bảng đầy đủ ở [Dữ liệu app nhận được khi người dùng đăng nhập](dang-nhap-sso-du-lieu-app).

## Bước tiếp theo

Thêm app ở [Thêm và quản lý app được đăng nhập](dang-nhap-sso-ung-dung), rồi báo cho app khi dữ liệu đổi bằng [webhook](dang-nhap-sso-webhook).
