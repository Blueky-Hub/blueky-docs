---
title: "Tham chiếu Khoá học: shortcode, dữ liệu Google, bảo mật"
nav_title: Tham chiếu
description: Tra shortcode Lộ trình, dữ liệu Course cho Google, hành vi khi đặt mật khẩu, xuất và xoá dữ liệu học viên, đường dẫn mặc định và các hook cho lập trình viên.
---

Trang này gom các chi tiết kỹ thuật của Blueky Course để bạn tra cứu. Các bước làm việc hằng ngày nằm ở [Tạo khoá học](khoa-hoc-tao-khoa) và [Tiến độ và cấp độ](khoa-hoc-tien-do-cap-do).

## Shortcode và đường dẫn

| Mục | Giá trị | Ghi chú |
|:---|:---|:---|
| Shortcode Lộ trình | `[blueky_course_path id=""]` | Đặt khối **Lộ trình** ở chỗ bạn muốn trên trang khoá. Có shortcode thì addon không tự chèn khối này ở cuối trang |
| Đường dẫn khoá | `/khoa-hoc/` | Đổi được bằng filter `blueky_course_slugs` |
| Đường dẫn bài | `/bai-hoc/` | Đổi được bằng filter `blueky_course_slugs` |

## Dữ liệu Course cho Google

Trang khoá đã xuất bản có dữ liệu có cấu trúc schema.org kiểu `Course` gồm tên, mô tả (lấy từ phần trích hoặc nội dung, tối đa 200 ký tự), địa chỉ, ngôn ngữ và đơn vị cung cấp là tên site của bạn. Bài học và các trang khác không in dữ liệu này. Nếu plugin SEO đã in dữ liệu tương tự, lập trình viên tắt hoặc sửa bằng filter `bk_course_schema` (trả về false là tắt).

## Khoá đặt mật khẩu

Khoá hoặc bài đang đặt mật khẩu mà người xem chưa nhập sẽ không hiện giao diện khoá học. Lộ trình và đề cương (tiêu đề cùng liên kết các bài) không in ra trang.

## Dữ liệu cá nhân của người học

Tiến độ gắn với tài khoản gồm bài đã xong, chặng đã qua và giờ hoàn thành. Dữ liệu này có mặt trong công cụ **Xuất dữ liệu cá nhân** và **Xoá dữ liệu cá nhân** của WordPress, dưới tên Blueky Course. Gỡ cài đặt addon cũng dọn sạch dữ liệu của nó.

## Hook cho lập trình viên

| Hook | Loại | Khi nào chạy |
|:---|:---|:---|
| `blueky_course_level_up` | action | Người đăng nhập lên cấp, nhận user, khoá, cấp mới, cấp cũ |
| `blueky_course_finished` | action | Người đăng nhập về đích |
| `blueky_course_newsletter_url` | filter | Sửa link bản tin |
| `blueky_course_offer_url` | filter | Sửa link sản phẩm trả phí |
| `blueky_course_slugs` | filter | Đổi đường dẫn khoá và bài |
| `bk_course_schema` | filter | Sửa hoặc tắt dữ liệu Google |

Trên trình duyệt, tài liệu nhận sự kiện `bkco:levelup` và `bkco:finished`.
