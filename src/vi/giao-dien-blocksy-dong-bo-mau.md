---
title: Đồng bộ màu và font với Blocksy
nav_title: Đồng bộ màu và font
description: Hồ sơ thương hiệu ghi màu và font vào bảng màu và kiểu chữ của Blocksy, kèm bảng ô màu nào giữ vai trò gì ở chế độ sáng và tối.
---

Trên site dùng Blocksy, màu và font của Hồ sơ thương hiệu chính là bảng màu và kiểu chữ trong Customizer của Blocksy. Lần đầu mở, Hồ sơ hiện đúng cái Blocksy đang dùng; khi bạn bấm **Lưu Hồ sơ thương hiệu**, giá trị mới được ghi ngược vào Blocksy.

## Cách hoạt động

- **Đọc:** Hồ sơ lấy màu từ `colorPalette` và font từ `rootTypography`, `h1Typography` đến `h6Typography` của Blocksy. Vì vậy màu và font không có bản lưu riêng trong hồ sơ.
- **Ghi:** chỉ những ô màu và font khác giá trị đang có mới bị đổi. Trước khi ghi, Blueky sao lưu các giá trị sắp đổi với ghi chú "Brand Profile", rồi làm mới CSS động của Blocksy.
- **Theme khác Blocksy:** màu và font được giữ trong chính Hồ sơ thương hiệu, không ghi vào theme.

## Vai trò màu nằm ở ô nào

Blocksy gọi các ô là `palette-color-N`. Hồ sơ dùng các ô sau ở chế độ sáng:

| Vai trò trong hồ sơ | Ô Blocksy | Ghi chú |
|---|---|---|
| Màu chủ đạo (primary) | `palette-color-1` | Blocksy dùng ô này cho nút |
| Bản tối của màu chủ đạo (primary_dark) | `palette-color-2` | Blocksy dùng ô này cho nút khi rê chuột |
| Tương phản, dùng cho chữ (contrast) | `palette-color-3` | |
| Màu phụ (secondary) | `palette-color-5` | |
| Nền khối phụ (surface) | `palette-color-7` | |
| Nền chính (base) | `palette-color-8` | |
| Màu nhấn phụ (accent) | `palette-color-9` | |
| Link trên nền tối (link_dark) | `palette-color-10` | |

Khi dựng trang, dùng các ô này qua slug `palette-color-N` hoặc biến CSS `var(--theme-palette-color-1)`, không gõ mã màu cố định.

## Chế độ tối

Bảng màu tối (`darkColorPalette`) chỉ được ghi khi site đã có chế độ tối của Blocksy: hoặc đã có bảng màu tối, hoặc đã bật extension Color Mode Switch của Blocksy Pro. Ở chế độ tối, vai trò đổi chỗ để nút vẫn nổi bật:

| Vai trò | Ô ở bảng màu tối |
|---|---|
| Bản tối của màu chủ đạo | `palette-color-1` |
| Màu chủ đạo | `palette-color-2` |
| Màu nhấn phụ | `palette-color-9` |
| Link trên nền tối | `palette-color-10` |

Nền tối lấy từ ô 8 của bảng màu tối; chưa có thì dùng `#212121`. Các ô còn lại để Blocksy quyết định.

## Font

Font của site cố định là Inter, cho cả tiêu đề và nội dung. Khi font nội dung khác giá trị đang có, Blueky cập nhật `rootTypography`; nếu chưa từng lưu thì dựng với cỡ 16px, dòng 1.65. Khi font tiêu đề khác, cả sáu cấp h1 đến h6 đổi theo; cấp nào chưa từng lưu được dựng với cỡ 40, 35, 30, 25, 20 và 16 px.

## Hoàn tác

Nếu màu mới không như ý, nhờ AI khôi phục bản "Brand Profile" gần nhất bằng ability `blocksy-restore-options` (xem [Sao lưu và khôi phục](giao-dien-blocksy-sao-luu)). Muốn đổi thêm một tuỳ chọn khác ngoài màu và font, xem [Tuỳ chọn toàn site](giao-dien-blocksy-tuy-chon).
