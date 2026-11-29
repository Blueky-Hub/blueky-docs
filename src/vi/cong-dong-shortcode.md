---
title: Shortcode số liệu cộng đồng và khoá học
nav_title: Shortcode số liệu
description: Bảng shortcode hiện số thành viên, bài đăng, khoá học, học viên, tiến độ trên trang WordPress, kèm nút Sao chép và lưu đệm 5 phút.
---

Dán shortcode vào trang, bài viết hoặc widget để hiện số liệu cộng đồng. Trang **Blueky › Cộng đồng › Shortcode** liệt kê đủ shortcode, có nút **Sao chép** và cột **Hiện tại** cho giá trị toàn site. Số tự làm mới mỗi 5 phút.

## Cách dùng

::: steps
@step Mở bảng Shortcode
Vào **Blueky › Cộng đồng › Shortcode**. Bảng chia ba nhóm: **Cộng đồng**, **Khoá học**, **Tài khoản**.

@step Sao chép shortcode
Bấm **Sao chép** cạnh shortcode bạn cần; nút đổi thành **Đã sao chép**.

@step Dán vào trang
Dán vào trang, bài viết hoặc widget. Thuộc tính `space="…"` và `course="…"` nhận slug hoặc id; bỏ đi để đếm toàn bộ.
:::

## Danh sách shortcode

| Shortcode | Hiện gì |
|:---|:---|
| `[blueky_community_members]` | Số thành viên cộng đồng đang hoạt động |
| `[blueky_community_online minutes="15"]` | Thành viên hoạt động trong N phút gần nhất (mặc định 15, từ 5 đến 1440) |
| `[blueky_community_posts space="slug"]` | Số bài đăng; thêm `space` để đếm một space |
| `[blueky_community_comments]` | Số bình luận |
| `[blueky_community_spaces]` | Số space đang mở |
| `[blueky_community_space_members space="slug"]` | Số thành viên một space (bỏ trống là mọi space) |
| `[blueky_community_courses]` | Số khoá học đang mở |
| `[blueky_community_sections course="slug"]` | Số chương |
| `[blueky_community_lessons course="slug"]` | Số bài học |
| `[blueky_community_students course="slug"]` | Số học viên đã ghi danh |
| `[blueky_community_completions course="slug"]` | Số lượt hoàn thành bài học của mọi học viên |
| `[blueky_community_my_progress course="slug"]` | Tiến độ (%) của người đang xem, trống khi chưa ghi danh |
| `[count-subscribers]` | Số tài khoản vai trò Subscriber |
| `[count-admins]` | Số tài khoản vai trò Quản trị viên |
| `[logged_in_subscriber_count]` | Số Subscriber đang có phiên đăng nhập còn hạn |

Ba shortcode cuối giữ tên cũ để nội dung từng thêm tay vào `functions.php` hay Code Snippets chạy tiếp; chỉ đăng ký khi tên đó chưa có.

::: note Space riêng tư
Thuộc tính `space` và `course` chỉ nhận space hoặc khoá công khai, trừ khi tác giả bài chứa shortcode là quản trị viên.
:::

## Shortcode khác của addon

- `[blueky_community_stats]`: hàng **Thành viên · Trực tuyến · Quản trị**, xem [Số liệu cộng đồng](cong-dong-so-lieu).
- `[bkc_roadmap]`: trang Lộ trình, xem [Trang Lộ trình](cong-dong-lo-trinh).
- `[bk_tag_content tag="…"]`: nội dung theo thẻ, xem [Thẻ thành viên](cong-dong-the-thanh-vien).

## Bước tiếp theo

Chọn số cần hiện, rồi kiểm tra trang ở chế độ [Xem như](cong-dong-xem-nhu) để chắc người lạ cũng thấy đúng.
