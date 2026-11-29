---
title: Kết nối hai site Blueky bằng mã
nav_title: Kết nối hai site
description: Nối site bán hàng với blog bằng mã kết nối để gắn link tour, sản phẩm vào bài viết và xem lượt khách, đơn hàng đến từ mỗi kết nối.
---

**Kết nối site** nối hai site cùng cài Blueky bằng một mã kết nối. Site cá nhân hoặc blog lấy tour, sản phẩm, trang… của site bán hàng để gắn link, đưa khách sang; site bán hàng biết lượt khách và đơn nào đến từ blog. Khách vẫn mua trên site bán hàng như bình thường, hai site không dùng chung giỏ hàng.

## Hai vai trong một kết nối

- **Site bán hàng** (site nguồn): chia sẻ nội dung bằng cách tạo mã kết nối.
- **Blog hoặc site cá nhân** (site nhận): dán mã để lấy nội dung về.

Một site có thể giữ cả hai vai với nhiều site khác nhau. Nội dung chia sẻ là chỉ đọc: site kia chỉ thấy tiêu đề, đường dẫn, ảnh, mô tả ngắn và giá của nội dung đã đăng.

::: tip Điều kiện
Cả hai site cài Blueky 0.1.28 trở lên và có [Mã bản quyền](cai-dat-he-thong-ma-ban-quyen) hợp lệ. Thiếu mã thì hai nút **Kết nối** và **Tạo mã kết nối** bị khoá và trang hiện khung **Cần License Key** với nút **Nhập License Key**. Site kia còn phải chạy HTTPS.
:::

## Cách dùng

Mở **Cài đặt → Kết nối site**. Thẻ này nằm trong nhóm **Trang web** của trang Cài đặt, và trong nhóm **Addon & module** của cột bên trái.

::: steps
@step Site bán hàng: tạo mã
Trong thẻ **Chia sẻ cho site khác**, bấm chọn nội dung muốn chia sẻ ở **Chia sẻ những gì** (ví dụ Tour, Sản phẩm; loại ít dùng nằm trong **Loại khác**). Bấm **Tạo mã kết nối** rồi **Sao chép mã**. Phải chọn ít nhất một loại.

@step Site cá nhân: dán mã
Trong thẻ **Lấy nội dung từ site khác**, dán mã vào ô **Mã kết nối** (mã bắt đầu bằng `bkc1.`) rồi bấm **Kết nối**. Mã chỉ dùng một lần và hết hạn sau 15 phút; hết hạn thì bấm **Tạo mã mới**.

@step Gắn link vào bài
Site bán hiện trong bảng **Site đã kết nối** với nhãn **Đang chạy**. Xem phần "Chèn tour, sản phẩm vào bài" bên dưới.

@step Xem số liệu
Bảng ở site bán hàng đếm lượt khách và đơn hàng đến qua từng kết nối.
:::

## Bảng Site đã kết nối

| Cột | Nội dung |
|---|---|
| **Site** | Tên và địa chỉ site kia, kèm chiều kết nối. |
| **Nội dung** | Ở site bán: bấm để đổi loại nội dung đang chia sẻ rồi **Lưu**; site kia nhận thay đổi ở lần đồng bộ kế tiếp. Ở blog: các loại đã nhận và số mục. |
| **Số liệu** | **lượt khách** và **đơn** (ở site bán). |
| **Trạng thái** | **Đang chạy**, kèm "Đồng bộ …" (blog) hoặc "Site kia đọc …" (site bán); **Lỗi** kèm lý do. |
| Nút | **Đồng bộ** (blog) lấy nội dung mới ngay; **Ngắt kết nối** gỡ kết nối. |

Blog tự làm mới nội dung mỗi giờ và khi bấm **Đồng bộ**. Trang ngoài site không bao giờ gọi sang site bán, nên tốc độ không bị ảnh hưởng. Mỗi loại nội dung lấy tối đa 300 mục.

## Chèn tour, sản phẩm vào bài

- **Mẫu Sản phẩm hệ sinh thái:** ngay khi kết nối, blog có sẵn mẫu "Sản phẩm hệ sinh thái · tên site"; chèn từ thẻ Patterns của trình soạn thảo.
- **Khối Sản phẩm hệ sinh thái:** gõ `/` rồi tìm tên khối; ở thanh bên chọn loại, số mục, dạng lưới hoặc danh sách, hoặc chọn đúng từng tour.
- **Link trong câu:** bôi đen chữ, bấm Link, gõ tên tour; tour của site bán hiện trong gợi ý kèm tên site.
- **Bài Yêu:** ô Trang sản phẩm của bài Yêu trong Phễu nội dung có nhóm "Từ site kết nối".
- **Shortcode** `[blueky_connected]` với các thuộc tính `site`, `type`, `items`, `count` (1 đến 24, mặc định 3), `columns` (1 đến 4, mặc định 3), `layout` (`grid` hoặc `list`), `image`, `excerpt`, `button`, `new_tab`.

Mọi đường dẫn sang site bán có đuôi `?ref=`. Site bán ghi lượt khách (cookie 30 ngày) và gắn nguồn vào đơn WooCommerce, đơn đặt chỗ và khoản thanh toán trong 30 ngày.

::: caution Cache trang
Site bán có bật cache trang thì để cache bỏ qua các đường dẫn có `?ref=`, nếu không lượt khách có thể không được đếm.
:::

## Gặp lỗi

| Bạn thấy | Làm gì |
|---|---|
| "Mã kết nối sai hoặc đã hết hạn." | Tạo mã mới ở site bán. |
| "Đây không phải mã kết nối Blueky." | Mã phải bắt đầu bằng `bkc1.`. |
| "Mã này của chính site này. Dán mã ở site kia." | Dán mã vào site còn lại. |
| "Site kia phải chạy HTTPS." | Chuyển site kia sang HTTPS. |
| "Site kia chưa có Kết nối site. Cập nhật Blueky ở site đó." | Cập nhật Blueky bên đó, xem [Cập nhật](cai-dat-he-thong-cap-nhat). |
| "Site kia chưa có License Key Blueky hợp lệ." | Nhập mã bản quyền ở site kia. |
| "Không đọc được khoá kết nối (salt của WordPress đã đổi)." | Ngắt rồi kết nối lại. |

## Ngắt kết nối

Bấm **Ngắt kết nối** ở dòng của site đó, bên nào bấm cũng được và bên kia tự gỡ theo. Link đã gắn vẫn mở được nhưng không còn cập nhật; muốn nối lại phải tạo mã mới.

## Ability MCP

Module có hai ability cho AI: `blueky-site/list-connected-items` (liệt kê nội dung lấy từ site kết nối) và `blueky-site/sync-connected-sites` (đồng bộ ngay), xem [Kết nối qua MCP](cai-dat-he-thong-ket-noi-mcp).
