---
title: Giao diện trang tài liệu
nav_title: Giao diện
description: Chọn kiểu tài liệu kỹ thuật hay trung tâm trợ giúp, đặt lời chào, menu thanh trên, liên kết hỗ trợ và chèn mục lục bằng shortcode.
---

Mục **Giao diện** trong **Cài đặt Docs** (Blueky › Cài đặt › nhóm Addon) quyết định trang `/docs/` trông thế nào. Chỉ quản trị viên thấy màn này.

## Cách dùng

::: steps
@step Mở Cài đặt Docs
Ở màn **Cấu trúc tài liệu**, bấm **Cài đặt Docs…**, rồi tìm mục **Giao diện**.

@step Chọn kiểu giao diện
Chọn **Tài liệu kỹ thuật** hoặc **Trung tâm trợ giúp** (xem bảng dưới).

@step Đặt lời chào, menu, liên kết hỗ trợ
Điền **Lời chào**, chọn **Menu thanh trên**, sửa **Liên kết hỗ trợ** nếu cần.

@step Lưu
Bấm **Lưu**. Thông báo **Đã lưu giao diện.** hiện ở đầu trang.
:::

## Các tuỳ chọn

| Nhãn | Ý nghĩa |
|---|---|
| **Kiểu giao diện** › **Tài liệu kỹ thuật** | Thanh bên dạng cây, mục lục, bản đồ liên kết |
| **Kiểu giao diện** › **Trung tâm trợ giúp** | Trang chủ có ô tìm kiếm lớn và thẻ danh mục kèm số bài; bài viết một cột; dành cho khách hàng |
| **Lời chào** | Dòng chào ở trang chủ trợ giúp; để trống thì hiện “Bạn cần giúp gì?” |
| **Menu thanh trên** | Menu hiện giữa thanh trên; mục menu có lớp CSS `bkd-cta` thành nút nổi bật bên phải; trên điện thoại gom vào nút Menu |
| **Liên kết hỗ trợ** | Dòng “Cần thêm trợ giúp? Gửi yêu cầu hỗ trợ” cuối mỗi bài; để trống thì dùng form yêu cầu của Blueky Support; chọn **Ẩn** để tắt |
| **Đa ngôn ngữ** | Công tắc bật tắt nhiều ngôn ngữ; chỉ hiện khi site không dùng addon Blueky Languages (xem [Tài liệu nhiều ngôn ngữ](trang-tai-lieu-da-ngon-ngu)) |
| **Địa chỉ theo ngôn ngữ** | Chỉ hiện khi site dùng Blueky Languages và có từ hai ngôn ngữ. **Trước /docs** (ví dụ `/vi/docs/…`, mặc định, giống các trang khác của site) hoặc **Sau /docs** (ví dụ `/docs/vi/…`). Dạng còn lại chuyển 301 sang dạng đã chọn |

**Menu thanh trên** có sẵn nút **Sửa** và **Tạo menu** dẫn tới màn menu của WordPress. Vị trí menu có tên **Thanh trên trang tài liệu** trong Giao diện › Menu.

## Mẫu trang và shortcode

- Theme khối có hai mẫu trong trình sửa site: **Trang tài liệu** (một tài liệu) và **Mục lục tài liệu**. Theme cổ điển như Blocksy dùng mẫu riêng của addon.
- Chèn mục lục tài liệu vào trang bất kỳ bằng shortcode `[bk_docs_index]`: mỗi bộ một khung liệt kê tài liệu và tổng số từ.
- Trang tài liệu chạy trong khung riêng (thanh trên, chế độ tối, thanh bên cao hết màn hình) và chỉ nạp CSS của chính Docs, nên nhanh và ít vỡ giao diện.

::: note Một kiểu cho cả site
Kiểu giao diện áp dụng cho mọi bộ tài liệu của site, không đặt riêng từng bộ.
:::

## Tiếp theo

Xem trang khách nhìn thấy ở [Khách đọc tài liệu](trang-tai-lieu-doc-tren-web), rồi quay lại [Cấu trúc tài liệu](trang-tai-lieu-cau-truc) để sắp xếp bài.
