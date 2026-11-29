---
title: Thêm và quản lý app được đăng nhập
nav_title: Quản lý app
description: Thêm app, nhập địa chỉ quay về, chọn ai được đăng nhập và loại app, lấy secret, đổi secret hoặc xoá app trong mục App của Blueky SSO.
---

Mỗi app bạn muốn cho đăng nhập bằng tài khoản site phải được đăng ký một lần trong mục **App** của trang **Blueky SSO**. Site chỉ đưa người dùng về những địa chỉ bạn đã đăng ký.

## Bảng App

Mục **App** liệt kê mọi app đã thêm. Mỗi dòng cho biết:

| Cột hoặc nhãn | Ý nghĩa |
|---|---|
| **App** | Tên app, loại (**Máy chủ** hoặc **Trình duyệt (PKCE)**) và các địa chỉ quay về. Chưa có địa chỉ nào thì hiện nhãn **Chưa có địa chỉ quay về** |
| **Client ID** | Mã định danh app (bắt đầu bằng `bk_`), có nút **Sao chép** |
| **Ai được đăng nhập** | Các vai trò được vào, hoặc **Mọi người** nếu không chọn vai trò nào |
| Webhook | Nếu app có địa chỉ webhook: địa chỉ đó và kết quả lần gửi gần nhất, ví dụ "200 · 3 phút trước" hoặc "lỗi" |

Cuối mỗi dòng có các nút **Sửa**, **Gửi thử** (chỉ khi có webhook), **Secret mới** (chỉ app **Máy chủ**) và **Xoá**.

## Cách dùng

::: steps
@step Mở form
Bấm **Thêm app** ở đầu mục **App**. Nếu chưa có app nào, form **App mới** mở sẵn. Muốn đổi app cũ thì bấm **Sửa** ở dòng của nó.

@step Nhập tên và địa chỉ quay về
Điền **Tên** (ví dụ "App thành viên") và **Địa chỉ quay về**: nơi app nhận người dùng sau khi đăng nhập (kỹ thuật gọi là callback hay redirect URI). Mỗi dòng một địa chỉ, phải khớp từng ký tự với địa chỉ app dùng.

@step Chọn ai được đăng nhập
Đánh dấu các vai trò WordPress được vào app. Không đánh dấu vai trò nào nghĩa là mọi người có tài khoản đều vào được.

@step Chọn loại app
Chọn **Máy chủ** nếu app có chỗ giữ bí mật (backend, Cloudflare Worker). Chọn **Trình duyệt** nếu app chạy hẳn trong trình duyệt hoặc là app điện thoại, không giữ được bí mật.

@step Lưu
Bấm **Thêm app** (hoặc **Lưu app** khi sửa). Với app **Máy chủ** mới, site hiện secret một lần duy nhất.
:::

## Các ô trong form

| Ô | Cách điền | Lưu ý |
|---|---|---|
| **Tên** | Tên dễ nhớ | Chỉ để bạn nhìn thấy |
| **Địa chỉ quay về** | Mỗi dòng một địa chỉ | Chỉ nhận `https`; `http` chỉ cho `localhost` khi đang phát triển. Có thể thêm cả địa chỉ chạy thử trên máy bên cạnh địa chỉ thật |
| **Webhook** | Không bắt buộc | Chỉ cho app **Máy chủ**; xem [Báo cho app khi thành viên thay đổi bằng webhook](dang-nhap-sso-webhook). Địa chỉ không hợp lệ bị bỏ trống và site báo "Đã lưu, nhưng địa chỉ webhook không hợp lệ" |
| **Ai được đăng nhập** | Chọn vai trò | App luôn nhận vai trò của người đăng nhập |
| **Loại app** | **Máy chủ** hoặc **Trình duyệt** | Đổi sang **Trình duyệt** sẽ bỏ secret và bỏ webhook của app |

## Secret và loại app

App **Máy chủ** có một secret, giống mật khẩu của app. Site chỉ lưu bản băm nên không xem lại được: nếu mất, bấm **Secret mới** để tạo cái khác. Bản cũ ngừng hoạt động ngay, nên cập nhật app trước khi người dùng đăng nhập tiếp.

App **Trình duyệt** không có secret. Thay vào đó nó dùng PKCE, một bước bảo vệ do chính app tạo ra mỗi lần đăng nhập; thư viện đăng nhập thường lo sẵn.

::: caution Secret chỉ hiện một lần
Sau khi rời trang, bạn không xem lại được secret. Hãy lưu nó vào nơi an toàn của app (ví dụ secret của Worker) ngay khi thấy.
:::

## Xoá app

Bấm **Xoá** rồi xác nhận "Xoá app này? App sẽ không đăng nhập được nữa." App bị xoá thôi đăng nhập được ngay; tài khoản người dùng trên site không bị ảnh hưởng.

## Bước tiếp theo

Cấu hình chung cho mọi app ở [Chọn trang đăng nhập và dữ liệu gửi cho app](dang-nhap-sso-thiet-lap). Muốn biết app nhận được những gì, xem [Dữ liệu app nhận được khi người dùng đăng nhập](dang-nhap-sso-du-lieu-app).
