---
title: Đọc và ghi hồ sơ thương hiệu qua MCP
nav_title: Đọc và ghi qua MCP
description: Hai ability MCP của Blueky cho Claude đọc và cập nhật hồ sơ thương hiệu: tham số, quyền cần có, phần nào đổi được và những lưu ý khi ghi màu, người tạo.
---

Khi site đã kết nối với Claude qua MCP, Claude đọc và sửa Hồ sơ thương hiệu bằng hai ability thuộc nhóm `blueky-site`. Cách này hữu ích khi bạn chưa có khoá AI cho nút **Điền nhanh bằng AI**, hoặc muốn đặt những mục chưa có ô trên màn hình như [giọng văn](thuong-hieu-giong-van).

## Hai ability

| Ability | Quyền cần có | Việc làm |
|---|---|---|
| `blueky-site/get-brand-profile` | Sửa bài viết (`edit_posts`) | Đọc hồ sơ |
| `blueky-site/update-brand-profile` | Quản trị (`manage_options`) | Ghi hồ sơ; chỉ trường được gửi mới đổi |

Mô tả của hai ability chỉ có tiếng Anh vì dành cho AI.

## Đọc hồ sơ

`get-brand-profile` trả tên, slogan, mô tả, giới thiệu, hình mẫu, giọng văn, màu theo vai trò kèm ô màu Blocksy, font, liên hệ, người tạo, người cùng làm, hồ sơ nội dung, sản phẩm nổi bật, logo và tiến độ. Phần tiến độ (`readiness`) và trạng thái AI luôn kèm theo để Claude biết mục nào còn thiếu.

| Tham số | Ý nghĩa |
|---|---|
| `part` | Chỉ lấy một số phần: `brand`, `creator`, `product`, `voice`, `look`, `website`, `contact`, `readiness` (mặc định tất cả) |
| `raw` | Kèm giá trị như đã lưu |
| `with_fields` | Kèm kiểu, nhãn, gợi ý của từng ô, danh sách sản phẩm có thể chọn, các tông giọng và mô hình AI |
| `lang` | Mã ngôn ngữ (ví dụ `en`) để lấy hồ sơ của ngôn ngữ đó; để trống là ngôn ngữ chính |

## Ghi hồ sơ

`update-brand-profile` nhận các nhóm sau; chỉ trường nào có mặt mới đổi.

| Nhóm | Gồm |
|---|---|
| Thương hiệu | `name`, `slogan` (cũng là Tiêu đề và Khẩu hiệu WordPress), `description`, `intro`, `models` |
| Giọng văn | `voice`, `tone`, `words_use`, `words_avoid` |
| Nội dung | `content`: tên sản phẩm, trạng thái (`selling` hoặc `waitlist`), người mua nhận được gì, khách hàng, không dành cho, nỗi đau, điểm khác biệt, câu chuyện, tên riêng, ngôn ngữ viết, xưng hô, văn nói (`some` hoặc `limited`), trang bán hàng, trang danh sách chờ, nơi đếm, Tài liệu hướng dẫn, trang phương pháp, trang Câu hỏi thường gặp |
| Màu, font, liên hệ | `colors`, `fonts`, `contact` (email, điện thoại, địa chỉ) |
| Người | `creator` (mã tài khoản), `creator_profile`, `team` |
| Sản phẩm nổi bật | `featured`: danh sách mã sản phẩm, tối đa 12 |
| Ngôn ngữ | `lang`: ngôn ngữ của hồ sơ đang ghi |

Trang bán hàng, trang danh sách chờ, Tài liệu hướng dẫn, trang phương pháp và trang Câu hỏi thường gặp là link: URL đầy đủ hoặc đường dẫn bắt đầu bằng "/".

## Lưu ý khi ghi

- Ability được đánh dấu có thể ghi đè dữ liệu, nên ứng dụng của bạn có thể hỏi xác nhận trước khi chạy.
- `colors` nhận màu theo vai trò; chỉ gửi `primary` thì màu tối của nút và link trên nền tối tự suy ra. Font luôn được lưu là Inter.
- Trên site dùng Blocksy, màu được ghi vào bảng màu Blocksy sau khi sao lưu; hoàn tác bằng ability `blueky-site/blocksy-restore-options`.
- `team` thay cả danh sách (tối đa 10 người), `[]` xoá hết.
- Chỉ ghi điều chủ site đã nói; không bịa câu chuyện hay con số.

```prompt Sao chép câu lệnh
Đọc Hồ sơ thương hiệu của site này. Với những mục còn trống, hỏi tôi thay vì tự đoán. Sau đó cập nhật tên, slogan và mô tả site theo nội dung tôi dán dưới đây, và đặt tông giọng Thân thiện.
```

Sau khi ghi, mở lại trang để kiểm tra kết quả trong [các bước của hồ sơ](thuong-hieu-tong-quan), hoặc xem [Điền nhanh bằng AI](thuong-hieu-dien-nhanh-ai) nếu muốn làm ngay trên màn hình.
