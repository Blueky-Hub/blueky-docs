---
title: Sửa header Blocksy bằng AI
nav_title: Sửa header bằng AI
description: Nhờ AI đọc và sắp xếp lại header Blocksy: logo, menu, nút, header trong suốt hoặc dính. Mỗi lần sửa có sao lưu và khôi phục được.
---

Module **Header Blocksy** cho AI đọc và sửa trình dựng header của Blocksy (theme mod `header_placements`): vị trí các phần tử trên máy tính và điện thoại, giá trị từng phần tử, và cài đặt cấp header như header trong suốt hoặc dính. Cần theme Blocksy và quyền `edit_theme_options`.

## Cách dùng

::: steps
@step Bảo AI đọc header hiện tại
AI gọi `blocksy-get-header`: trả bố cục theo thiết bị (`desktop`, `mobile`), từng hàng (`top-row`, `middle-row`, `bottom-row`, `offcanvas`) và vị trí (`start`, `middle`, `end`, `start-middle`, `end-middle`), giá trị mỗi phần tử và danh sách bản sao lưu. Site chưa từng lưu header thì kết quả là mặc định của Blocksy (`is_default`).

@step Nói bạn muốn đổi gì
Ví dụ: đặt logo bên trái, menu và nút bên phải; hoặc làm header trong suốt ở trang chủ.

@step AI gọi `blocksy-update-header`
Blueky sao lưu trước, ghi thay đổi, rồi làm mới CSS động của Blocksy. Kết quả trả `backup_id` và bố cục mới.

@step Xem lại và hoàn tác nếu cần
Mở site kiểm tra. Chưa ưng thì nhờ AI gọi `blocksy-restore-header`.
:::

## Ba phần của một lần sửa

| Trường | Dùng để | Cách gộp |
|---|---|---|
| `layout` | Đặt phần tử vào hàng và vị trí, theo `desktop` hoặc `mobile` | Chỉ thay những vị trí được gửi, vị trí khác giữ nguyên |
| `items` | Đổi giá trị từng phần tử (ví dụ `headerRowHeight` của `middle-row`) | Gộp sâu vào giá trị đang có |
| `settings` | Cài đặt cấp header | Gộp sâu, danh sách thì thay hẳn |

Id phần tử gồm: `logo`, `menu`, `menu-secondary`, `button`, `search`, `cart`, `socials`, `text`, `trigger`, `mobile-menu`, `offcanvas-logo` và các hàng `top-row`, `middle-row`, `bottom-row`, `offcanvas`. Phần tử nhân bản có dạng `button~Xy12Ab`; dấu `~` và chữ hoa thường được giữ nguyên. Có thể truyền `section` nếu muốn sửa header khác header đang dùng (thường là `type-1`) và `note` để ghi chú vào bản sao lưu.

## Header trong suốt và header dính

Trong `settings`:

- Header trong suốt: `has_transparent_header` là `yes`, kèm `transparent_conditions` là danh sách điều kiện, mỗi điều kiện có `type` (`include` hoặc `exclude`) và `rule` (ví dụ `everywhere`, `front_page`, `blog`, `singulars`, `archives`, `404`, `search`).
- Header dính: `has_sticky_header` là `yes`.

Màu ở trạng thái trong suốt đặt riêng cho từng phần tử trong `items`, ví dụ `menu.transparentMenuFontColor`, `logo.transparentSiteTitleColor`, `button.transparentHeaderButtonFontColor`.

::: tip Tra tên tuỳ chọn trước khi đổi
Chưa biết tên một tuỳ chọn của phần tử? Nhờ AI tra bằng `blocksy-list-options` với `scope` là `header` (xem [Danh mục, CSS và extension](giao-dien-blocksy-tuy-chinh)).
:::

::: note Giới hạn
Người không có quyền `unfiltered_html` (quản trị site con trên multisite) bị lọc HTML trong giá trị gửi lên. Mỗi module giữ tối đa 10 bản sao lưu; xem [Sao lưu và khôi phục](giao-dien-blocksy-sao-luu).
:::

Việc kế tiếp thường là [sửa footer](giao-dien-blocksy-footer) cho cùng phong cách.
