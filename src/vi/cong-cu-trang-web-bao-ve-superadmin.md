---
title: Bảo vệ superadmin và plugin Blueky
nav_title: Bảo vệ superadmin
description: Giải thích vì sao chỉ superadmin Blueky mới sửa được tài khoản superadmin và tắt, xoá, cập nhật plugin Blueky, và cách xử lý khi gặp thông báo chặn.
---

Blueky có một lớp bảo vệ chạy ngầm để plugin và tài khoản quản lý nó không bị đổi nhầm hoặc bị lợi dụng. Lớp này không có màn hình cài đặt; bạn chỉ gặp nó khi một thao tác bị chặn kèm thông báo. Hiểu nó giúp bạn biết đó là chủ ý, không phải lỗi.

## Lớp bảo vệ làm gì

**Superadmin Blueky** là tài khoản quản trị viên có cả tên đăng nhập lẫn email khớp danh sách được cấp. Người không có tên trong danh sách này, kể cả quản trị viên khác:

- không sửa, không xoá, không đổi vai trò và không đổi email hay tên đăng nhập của tài khoản superadmin (dòng của tài khoản đó trong danh sách Người dùng không cho tích chọn và có biểu tượng khoá);
- không đăng ký, không tạo hoặc sửa một tài khoản khác thành tên đăng nhập hay email đã dành riêng cho superadmin;
- không tắt, không xoá, không cập nhật, không ghi đè gói cài hay sửa tệp của plugin Blueky và các addon.

Quản trị viên khác vẫn dùng các màn nội dung, thương hiệu và cài đặt của Blueky như thường. Riêng Kho addon, Addon Blueky, Cập nhật và Mã bản quyền chỉ hiện với superadmin Blueky.

## Thông báo bạn có thể gặp

| Thông báo | Nghĩa là |
|---|---|
| Chỉ superadmin Blueky mới làm được việc này. | Bạn đang làm việc chỉ superadmin được phép (ví dụ sửa tệp plugin Blueky). |
| Chỉ superadmin Blueky mới cài hoặc cập nhật được plugin Blueky. | Việc cài hoặc cập nhật gói Blueky bị chặn với tài khoản của bạn. |
| Chỉ superadmin Blueky mới xoá được tài khoản superadmin Blueky. | Bạn thử xoá một tài khoản được bảo vệ. |
| Tên đăng nhập hoặc email này dành riêng cho superadmin Blueky. | Bạn nhập tên hay email đã được dành riêng. Chọn tên khác. |

## Cách xử lý

::: steps
@step Kiểm tra bạn cần việc gì
Cập nhật plugin Blueky: dùng trang **Cập nhật** trong Blueky bằng tài khoản superadmin. Các việc khác của site vẫn làm bình thường.

@step Nhờ superadmin
Nếu bạn là chủ site nhưng không có tên trong danh sách, nhờ người quản trị Blueky của bạn làm giúp.

@step Liên hệ hỗ trợ
Cần thêm tài khoản vào danh sách, gửi yêu cầu qua **Hỗ trợ Blueky** (cuối cột Cài đặt).
:::

## Lưu ý

- Lớp bảo vệ nằm trong thư mục `mu-plugins` nên vẫn chạy khi plugin Blueky bị tắt hoặc xoá, và Blueky tự cập nhật nó cùng plugin.
- Các lệnh chạy từ máy chủ (WP-CLI) và tác vụ định kỳ (cron) không bị chặn, vì người có quyền vào máy chủ vốn đã vượt qua mọi plugin.
- Người quản lý hosting có thể đổi danh sách bằng hằng `BLUEKY_SUPERADMINS` trong `wp-config.php`, hoặc gỡ hẳn lớp này bằng `BLUEKY_GUARD` đặt thành `false` rồi xoá tệp trong `mu-plugins`. Chỉ làm khi bạn hiểu hệ quả.

## Tiếp theo

Việc cập nhật và License Key nằm ở [Cài đặt](cai-dat). Các việc Blueky tự làm ngầm khác: [Việc Blueky chạy ngầm](cong-cu-trang-web-chay-ngam). Đọc thêm ở [Tổng quan công cụ trang web](cong-cu-trang-web-tong-quan).
