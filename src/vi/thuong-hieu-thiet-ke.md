---
title: Bước 3: Logo, favicon và màu thương hiệu
nav_title: Logo và màu
description: Chọn logo và favicon, lấy màu chủ đạo từ logo, đặt màu nhấn phụ, kiểm tra màu nút ở chế độ sáng và tối rồi áp màu vào giao diện, kể cả Blocksy.
---

Bước **Thiết kế** có một thẻ **Logo & màu** gồm logo, favicon, màu chủ đạo, màu nhấn phụ và phần xem trước. Bạn chỉ chọn một màu chủ đạo; các màu còn lại (chữ, nền, nền phụ, màu tối của nút, link trên nền tối) Blueky tự sinh từ màu đó. Font của site cố định là Inter.

## Cách dùng

::: steps
@step Chọn logo và favicon
Ở **Logo** và **Favicon**, bấm **Chọn** (hoặc **Đổi**) để lấy ảnh từ Thư viện. Bấm **Bỏ** để gỡ ảnh. Logo và favicon là của WordPress nên đổi ở đây cũng đổi ở Tuỳ chỉnh giao diện.

@step Để Blueky lấy màu chủ đạo
Lần đầu chưa lưu màu, Blueky tự lấy màu từ logo (hoặc favicon), ô **Màu chủ đạo** ghi "lấy từ logo". Muốn lấy lại về sau, bấm **Lấy màu theo logo**: Blueky hỏi trước khi thay bảng màu.

@step Chỉnh màu nếu muốn
Bấm ô màu để chọn màu khác, hoặc sửa mã màu. Mã ngắn như #FFF tự đổi thành #FFFFFF khi lưu. Có màu thứ hai của thương hiệu thì chọn **Thương hiệu có màu nhấn phụ** và chọn màu đó.

@step Kiểm tra màu ở chế độ sáng và tối
Xem **Màu nút ở chế độ sáng và tối** cùng các dòng kiểm tra; sửa tay màu tối nếu cần.

@step Xem bảng "sẽ đổi gì" và lưu
Bảng **Khi lưu, bảng màu Blocksy sẽ đổi** liệt kê màu **Hiện tại** và **Sau khi lưu**. Bấm **Lưu Hồ sơ thương hiệu** để áp dụng, hoặc **Hoàn tác** để bỏ thay đổi vừa sửa.
:::

## Các màu trong hồ sơ

| Màu (vai trò) | Cách có được |
|---|---|
| **Nút (màu chủ đạo)** | Bạn chọn, hoặc lấy từ logo |
| **Nút, bản tối** | Sinh từ màu chủ đạo: cùng sắc, sáng hơn, để nút nổi trên nền tối. Cũng là màu nút khi rê chuột ở chế độ sáng |
| **Link trên nền tối** | Sinh từ màu chủ đạo cho đọc rõ trên nền tối |
| **Màu nhấn phụ** | Tự sinh, hoặc màu của bạn khi chọn **Thương hiệu có màu nhấn phụ** |
| **Chữ**, **Nền**, **Nền phụ**, **Màu phụ** | Sinh từ màu chủ đạo |

Ở **Màu nút ở chế độ sáng và tối**, mỗi chế độ có dòng kiểm tra tương phản: nút trên nền tối cần từ 3:1, chữ trắng trên nút cần từ 4,5:1, link trên nền tối cần từ 4,5:1. Bấm mẫu màu tối hoặc mẫu link để chỉnh tay; khi đó đổi màu chủ đạo sẽ không ghi đè màu tối đã sửa. Nút **Suy lại màu tối từ màu chủ đạo** trả về màu tự sinh.

## Áp màu vào giao diện

- **Site dùng Blocksy:** khi lưu, màu được ghi vào bảng màu của Blocksy (bản sáng, và bản tối khi site có chế độ tối), sau khi sao lưu. Thông báo là **Đã lưu và áp vào Blocksy.** Vai trò ứng với ô màu: màu chủ đạo ô 1, nút bản tối ô 2, chữ ô 3, màu phụ ô 5, nền phụ ô 7, nền ô 8, màu nhấn phụ ô 9, link trên nền tối ô 10.
- **Giao diện khác:** màu và font lưu trong hồ sơ.

::: caution Lưu là đổi màu cả site
Bảng "sẽ đổi gì" cho bạn thấy trước từng ô màu sẽ đổi. Cần quay lại bản trước thì dùng **Hoàn tác** trước khi lưu; sau khi lưu, khôi phục qua ability `blueky-site/blocksy-restore-options`. Chi tiết ở [đọc và ghi hồ sơ qua MCP](thuong-hieu-mcp).
:::

Tiếp theo: [bước 4, trang web và liên hệ](thuong-hieu-website-lien-he). Quay lại [bán gì, cho ai](thuong-hieu-ban-gi-cho-ai).
