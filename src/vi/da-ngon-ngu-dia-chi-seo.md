---
title: Địa chỉ /mã/, hreflang và SEO nhiều ngôn ngữ
nav_title: Địa chỉ và SEO
description: Hiểu cách addon đặt địa chỉ /en/ cho từng ngôn ngữ, thêm hreflang, thẻ lang, canonical, sitemap và chuyển hướng để Google hiểu đúng bản dịch.
---

Blueky Languages lo các việc kỹ thuật SEO cho site nhiều ngôn ngữ mà bạn không cần cấu hình thêm. Trang này liệt kê những gì addon làm để bạn kiểm tra được.

## Địa chỉ

Ngôn ngữ chính giữ nguyên địa chỉ; ngôn ngữ khác nằm dưới `/mã/`, ví dụ `/en/about/`. Slug của bản dịch chỉ cần duy nhất trong cùng một ngôn ngữ, nên bản dịch giữ được slug của bản gốc (`/about/` và `/en/about/`). Trang chủ của ngôn ngữ phụ là `/mã/`.

## Thẻ cho công cụ tìm kiếm

| Thẻ | Khi nào có | Nội dung |
|---|---|---|
| **hreflang** | Trang có từ hai bản (đã đăng) | Một thẻ cho mỗi ngôn ngữ, thêm `x-default` trỏ về bản tiếng chính |
| Thẻ **lang** của trang | Trang addon quản lý | Mã ngôn ngữ kèm vùng (ví dụ `en-US`) thay cho thẻ gốc |
| **canonical** và địa chỉ Open Graph | Trang có ngôn ngữ phụ | Giữ tiền tố `/mã/` kể cả với SEOPress, Yoast, Rank Math |
| Link logo | Trang ngôn ngữ phụ | Bấm logo về trang chủ của ngôn ngữ đang xem, không phải trang chủ gốc |

Trang tìm kiếm, trang 404, trang phân trang, bản dịch đặt noindex và bản dịch có mật khẩu không có hreflang. Ngôn ngữ viết từ phải sang trái (như Ả Rập, Do Thái) được đặt chiều chữ đúng.

Trang chủ, trang blog, kho lưu trữ của loại nội dung được dịch (như `/video/` ↔ `/vi/video/`), trang bài và chuyên mục đều có hreflang khi có bản dịch tương ứng.

## Sitemap và bộ nhớ đệm

- Sitemap `wp-sitemap.xml` liệt kê mọi ngôn ngữ của trang và chuyên mục; khi trang chủ là "bài mới nhất", trang chủ `/mã/` của từng ngôn ngữ phụ được thêm riêng. Sitemap chuyên mục, thẻ của SEOPress, Yoast, Rank Math cũng liệt kê đủ ngôn ngữ.
- Đăng, bỏ đăng, chuyển thùng rác hoặc đổi slug một bản thì bộ nhớ đệm trang của các bản còn lại trong nhóm được làm mới (LiteSpeed Cache, WP Rocket, W3 Total Cache, WP Super Cache).

## Chuyển hướng

- Địa chỉ ngôn ngữ chính có tiền tố (ví dụ `/vi/…` khi `vi` là tiếng chính) chuyển 301 về địa chỉ không tiền tố.
- `/vi/wp-login.php`, `/vi/wp-admin/`, `wp-signup.php`, `wp-activate.php`, `xmlrpc.php` chuyển 301 sang đường không tiền tố.
- Địa chỉ cũ của WPML hoặc Polylang (`?lang=`, tên miền, tiền tố cũ) được chuyển hướng sau khi bạn [chuyển dữ liệu](da-ngon-ngu-chuyen-tu-wpml).

::: caution Đổi tiếng chính
Đổi tiếng chính làm địa chỉ của hai ngôn ngữ đổi chỗ, Google cần thời gian học lại. Chỉ đổi khi thật sự cần, xem [đặt làm tiếng chính](da-ngon-ngu-ngon-ngu).
:::

## Cách kiểm tra

::: steps
@step Mở một trang đã có bản dịch
Mở trang ở ngôn ngữ chính và ở ngôn ngữ phụ ngoài site.

@step Xem mã nguồn trang
Tìm `hreflang` trong phần `<head>`: mỗi ngôn ngữ một thẻ và một thẻ `x-default`.

@step Xem sitemap
Mở `/wp-sitemap.xml` và tìm địa chỉ `/mã/…`.
:::

## Tiếp theo

Tên site và mẫu tiêu đề SEO riêng cho từng ngôn ngữ: [tên site và tiêu đề SEO](da-ngon-ngu-ten-site-seo). Đặt cho khách đổi ngôn ngữ: [nút chuyển ngôn ngữ](da-ngon-ngu-nut-chuyen).
