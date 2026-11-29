---
title: Gọi món: thực đơn có giỏ hàng cho nhà hàng
nav_title: Gọi món
description: Chọn danh mục sản phẩm làm thực đơn của nhà hàng, bật hình thức ăn tại bàn, mang về hay giao hàng, rồi để khách gọi món và thanh toán qua WooCommerce.
---

Gọi món biến một bài nhà hàng thành thực đơn có giỏ hàng: khách chọn món, chọn ăn tại bàn, mang về hoặc giao hàng rồi thanh toán bằng trang thanh toán WooCommerce. Chức năng này cần WooCommerce đang chạy; món là sản phẩm WooCommerce và nhóm món là danh mục sản phẩm.

## Điều kiện

- WooCommerce đã cài và chạy. Thiếu WooCommerce thì chức năng **Gọi món** không hoạt động và màn **Đơn gọi món** không có.
- Loại **Nhà hàng** đang bật và chức năng **Gọi món** được tích trong [Cài đặt đặt chỗ](dat-dich-vu-loai-dat-cho).
- Các món đã có trong WooCommerce, đặt trong những danh mục sản phẩm mà bạn dùng làm nhóm món (ví dụ Cà phê, Thức ăn nhẹ).

## Cách dùng

::: steps
@step Tạo món trong WooCommerce
Mỗi món là một sản phẩm, xếp vào danh mục sản phẩm. Sản phẩm có biến thể (size, topping) cho khách chọn khi thêm vào giỏ.

@step Chọn thực đơn cho nhà hàng
Mở bài nhà hàng, hộp **Blueky Booking: gọi món**, ô **Thực đơn (danh mục sản phẩm)** và tích các danh mục. Mỗi danh mục là một nhóm món, hiện theo thứ tự.

@step Chọn hình thức nhận món
Ô **Hình thức nhận món**: **Ăn tại bàn**, **Mang về**, **Giao hàng**. Mặc định bật cả ba.

@step Ghi chú dưới giỏ hàng (tuỳ chọn)
Ví dụ "Giao trong bán kính 3 km, miễn phí từ 200.000đ".

@step Đăng bài
Thực đơn hiện ở cuối bài nhà hàng. Để trống ô **Thực đơn** thì thực đơn không hiện.
:::

::: tip Quét mã QR ở bàn
Thêm `?ban=5` vào đường dẫn trang nhà hàng để khách quét xong tự chọn **Ăn tại bàn**, bàn 5. In mỗi bàn một mã QR với số bàn riêng.
:::

## Đặt thực đơn ở trang khác

Dùng shortcode `[bk_menu id="123"]` (ID của bài nhà hàng). Đặt shortcode trong nội dung bài thì thực đơn không tự hiện thêm lần nữa ở cuối bài.

## Khách thấy gì

| Phần | Nội dung |
|---|---|
| **Nhóm món** | Thanh chuyển giữa các danh mục |
| **Tìm món** | Ô tìm trong thực đơn |
| Nút **+** trên mỗi món | Thêm vào giỏ; món có biến thể mở hộp chọn kèm nút **Thêm vào giỏ**. Món hết hàng hiện **Hết món** |
| **Giỏ hàng của bạn** | Danh sách món, tăng giảm số lượng, nút **Gỡ**, và **Chưa có món nào** khi giỏ rỗng |
| **Số bàn** | Ô bắt buộc khi chọn **Ăn tại bàn** |
| **Nhập mã giảm giá** | Ô và nút **Áp dụng**; mã là mã giảm giá WooCommerce |
| **Thanh toán** | Chuyển tới trang thanh toán WooCommerce |

Trên điện thoại có thanh **Xem giỏ hàng** cố định ở cuối. Giỏ là giỏ WooCommerce thật, nên cổng thanh toán và mã giảm giá chạy như bình thường, và giá luôn tính ở máy chủ.

Khi đơn được tạo, hình thức nhận món, số bàn và nhà hàng được ghi vào đơn. Dòng **Gọi món** hiện trong đơn ở trang quản trị, trong email của WooCommerce và trong trang cảm ơn. Chỉ đơn có ít nhất một món thuộc thực đơn của nhà hàng mới được đánh dấu là đơn gọi món.

Tiếp theo, theo dõi đơn ở [Đơn gọi món](dat-dich-vu-don-goi-mon) và xem [Nhà hàng: giờ mở cửa, sức chứa và đặt bàn](dat-dich-vu-nha-hang).
