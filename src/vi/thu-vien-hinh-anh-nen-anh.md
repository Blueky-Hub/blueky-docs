---
title: Tối ưu hoá và tải lên hình ảnh
nav_title: Tối ưu hoá ảnh
slug: optimize-and-upload-images
description: Tải ảnh lên đúng cách, bật Nén ảnh để ảnh JPG, PNG tự chuyển sang WebP nhẹ hơn, chọn mức chất lượng và hiểu ảnh nào được giữ nguyên.
---

Ảnh nặng làm cả site chậm. Blueky giải quyết ở hai chỗ: lúc bạn tải ảnh lên, module **Nén ảnh** tự chuyển JPG và PNG sang WebP; lúc trang hiển thị, ảnh chèn bằng đường dẫn vẫn nhận kích thước và tải lười đúng cách. Trang này nói cách dùng cả hai và vài thói quen tải ảnh nên có.

## Tải ảnh lên đúng cách

::: steps
@step Chuẩn bị tệp
Đặt tên chữ thường, nối bằng gạch ngang, ví dụ `tour-sapa.jpg`.

@step Kéo thả vào
Mở [Thư viện](thu-vien-hinh-anh-anh) rồi kéo ảnh vào màn hình. Ở màn **Thêm tệp mới** của WordPress, kéo ảnh vào khung viền đứt hoặc bấm **Chọn tệp**.

@step Thêm mô tả
Mở ảnh trong Thư viện và mô tả nó bằng một câu ngắn ở ô **Mô tả cho Google và người khiếm thị**, xem [Chi tiết ảnh](thu-vien-hinh-anh-chi-tiet-anh).
:::

::: tip Giữ ảnh dưới 200 KB
Ảnh lớn làm chậm cả site. Giảm kích thước trước khi tải, và để Nén ảnh lo phần còn lại. Ảnh JPG, PNG tự nén sang WebP khi tải lên nếu **Nén ảnh** đang bật.
:::

## Bật và chỉnh Nén ảnh

Mở **Cài đặt** › **Nâng cao** › **Nén ảnh** (chỉ quản trị viên).

::: steps
@step Bật tự nén
Tích **Nén ảnh mỗi khi tải lên** (ô **Tự nén ảnh**). Mặc định module đang bật.

@step Chọn chất lượng
Nhập số từ 1 đến 100 ở ô **Chất lượng**. Mặc định là 82, một mức cân bằng tốt; dùng 90 trở lên nếu cần ảnh thật nét, ví dụ portfolio ảnh.

@step Lưu
Bấm **Lưu**, thông báo **Đã lưu.** hiện ra.

@step Tải ảnh như thường
Từ giờ ảnh JPG, PNG tải lên được nén tự động.
:::

## Điều gì xảy ra với ảnh

| Trường hợp | Kết quả |
|---|---|
| Ảnh JPG, PNG tải lên mới | Bản gốc được thay bằng tệp `.webp`; các cỡ thu nhỏ cũng là WebP |
| Ảnh đã có trên site | Không bị đụng tới |
| GIF, SVG, AVIF | Giữ nguyên (GIF có thể là ảnh động) |
| Bản WebP nặng hơn hoặc bằng bản gốc | Giữ bản gốc |
| Logo, favicon (ảnh tải lên từ ô Logo hay Favicon của Hồ sơ thương hiệu, hoặc tên tệp có `logo`, `favicon`, `site-icon`, `app-icon`) | Giữ nguyên để không lệch màu thương hiệu |
| Tệp plugin khác nhận ngoài luồng Media (ví dụ biểu mẫu ngoài site) | Giữ nguyên |

Thông tin IPTC và EXIF của ảnh gốc (chú thích, tác giả, bản quyền) được giữ lại, và ảnh chụp bằng điện thoại được xoay đúng chiều trước khi lưu. Nén áp dụng cho ảnh tải qua Thư viện, màn Thêm tệp mới, trình soạn khối, REST, MCP và WP-CLI.

::: caution Máy chủ chưa hỗ trợ WebP
Nếu hosting chưa ghi được WebP (thiếu GD hoặc Imagick có WebP), trang hiện cảnh báo và ảnh vẫn tải lên bình thường, chỉ chưa được nén cho tới khi hosting bật tính năng này.
:::

## Ảnh chèn bằng đường dẫn

Trang tạo bằng mẫu, Markdown hoặc AI thường chỉ có đường dẫn ảnh, không có mã ảnh trong Thư viện. Thiếu mã, WordPress không thêm `srcset`, kích thước hay ưu tiên tải, nên điện thoại có thể tải ảnh gốc to. Module **Ảnh trong nội dung** chạy ngầm, không có màn hình: nó tự nhận ra ảnh thuộc thư mục tải lên của site và thêm lớp `wp-image-<mã>` để WordPress làm phần còn lại. Ảnh ở nơi khác, hoặc ảnh đã có lớp này, được giữ nguyên. Người làm web có thể tắt bằng bộ lọc `blueky_content_images`.

## Dùng với AI qua MCP

| Ability | Làm gì |
|---|---|
| `blueky-site/get-webp-settings` | Cho biết nén có bật không (`enabled`), chất lượng (`quality`) và máy chủ có hỗ trợ WebP không (`supported`) |
| `blueky-site/update-webp-settings` | Bật hoặc tắt nén, đặt chất lượng 1–100; chỉ trường nào gửi mới đổi |

Cả hai cần quyền quản lý cài đặt site (quản trị viên).

## Bước tiếp theo

Ảnh cũ chưa nén vẫn nằm trong Thư viện: dọn bớt bằng [Dọn ảnh không dùng](thu-vien-hinh-anh-don-anh), hoặc thay từng ảnh bằng bản nhẹ qua [Chi tiết ảnh](thu-vien-hinh-anh-chi-tiet-anh).
