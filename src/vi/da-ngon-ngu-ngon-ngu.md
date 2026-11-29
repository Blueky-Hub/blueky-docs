---
title: Thêm, gỡ và đổi ngôn ngữ chính của site
nav_title: Quản lý ngôn ngữ
description: Thêm ngôn ngữ vào khối Ngôn ngữ, gỡ ngôn ngữ không dùng và đặt tiếng chính; hiểu địa chỉ /mã/ và điều gì xảy ra với nội dung đang có.
---

Khối **Ngôn ngữ** là bảng đầu tiên của trang **Blueky › Cài đặt › Đa ngôn ngữ**. Ở đây bạn quyết định site nói những tiếng nào và tiếng nào là tiếng chính.

## Bảng Ngôn ngữ

| Cột | Ý nghĩa |
|---|---|
| **Ngôn ngữ** | Mã (viết hoa) và tên hiện cho khách; ngôn ngữ chính có nhãn **chính** |
| **Địa chỉ** | Đường dẫn trang chủ của ngôn ngữ đó: `/` cho tiếng chính, `/en/` cho tiếng Anh |
| **Nội dung** | Số trang, bài thuộc ngôn ngữ đó (tính theo các loại nội dung đang dịch) |

Ngôn ngữ đứng đầu là tiếng chính: địa chỉ không có tiền tố. Ngôn ngữ khác nằm dưới `/mã/`. Dấu (?) cạnh tiêu đề nhắc: đổi tiếng chính làm đổi địa chỉ của cả hai ngôn ngữ.

## Thêm ngôn ngữ

::: steps
@step Chọn ngôn ngữ
Ở ô **Thêm ngôn ngữ**, chọn trong danh sách (đã bỏ các tiếng bạn có rồi). Mã trở thành tiền tố địa chỉ, ví dụ `/vi/` cho tiếng Việt.

@step Đặt tên hiện cho khách
Ô **Tên hiện cho khách** tự điền tên gốc (Tiếng Việt, English, Français…). Sửa nếu muốn, hoặc để trống để dùng tên gốc.

@step Bấm Thêm
Bạn thấy thông báo "Đã thêm ngôn ngữ. Nội dung đang có được gán ngôn ngữ chính."
:::

Danh sách có 26 ngôn ngữ, từ tiếng Việt, Anh, Pháp, Đức, Nhật, Hàn, Trung đến Lào, Khmer, Thái. Tối đa 20 ngôn ngữ mỗi site. Mã phải có dạng `en`, `vi` hoặc `pt-br`; sai thì báo "Mã ngôn ngữ phải có dạng en, vi hoặc pt-br."

Site còn một ngôn ngữ thì đầu trang có thẻ việc **Thêm ngôn ngữ thứ hai** với nút **Thêm ngôn ngữ**.

## Đặt làm tiếng chính

Bấm **Đặt làm tiếng chính** ở dòng ngôn ngữ muốn đổi, rồi xác nhận câu hỏi "Đặt làm tiếng chính? Địa chỉ hai tiếng sẽ đổi chỗ; Google cần thời gian học lại." Tiếng chính mất tiền tố, tiếng cũ nhận tiền tố.

## Gỡ ngôn ngữ

Bấm **Gỡ** rồi xác nhận "Gỡ ngôn ngữ này? Bản dịch vẫn giữ nhưng không hiện ngoài site nữa." Bản dịch vẫn còn dưới dạng bản nháp, mở được trong danh sách. Tên site, khẩu hiệu và mẫu tiêu đề SEO riêng của ngôn ngữ đó bị xoá. Không gỡ được tiếng chính.

::: caution Plugin dịch khác đang bật
Khi WPML hoặc Polylang còn chạy, thẻ việc hiện "WPML vẫn đang chạy" và addon chỉ chuyển dữ liệu. Xem [chuyển từ plugin cũ](da-ngon-ngu-chuyen-tu-wpml).
:::

## Tiếp theo

Chọn [loại nội dung có bản dịch](da-ngon-ngu-noi-dung), rồi [tạo bản dịch cho từng trang](da-ngon-ngu-ban-dich). Hiểu cách địa chỉ hoạt động ở [địa chỉ và SEO](da-ngon-ngu-dia-chi-seo).
