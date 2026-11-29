---
title: Đơn gọi món: theo dõi và chuyển trạng thái
nav_title: Đơn gọi món
description: Theo dõi đơn gọi món hôm nay, xem món, bàn, hình thức nhận và ghi chú, rồi bấm Đang làm, Xong hoặc Huỷ cho từng đơn. Cần WooCommerce.
---

Màn **Đơn gọi món** là bảng theo dõi cho bếp và quầy: mọi đơn khách đặt từ thực đơn nhà hàng, mới nhất trước. Màn này cần WooCommerce vì đơn gọi món là đơn WooCommerce.

## Mở màn

Vào **Blueky → Bán hàng → Nhà hàng → Đơn gọi món**. Mục chỉ hiện khi WooCommerce đang chạy và chức năng **Gọi món** đã bật. Cần quyền xem đơn WooCommerce. Trên **Tổng quan** có thẻ tóm tắt số đơn hôm nay và số đơn đang chờ làm.

## Cách dùng

::: steps
@step Theo dõi đơn hôm nay
Để trang này mở, danh sách **Hôm nay** tự làm mới mỗi phút.

@step Xem đơn
Xem món, bàn ăn tại chỗ, mang về hay giao hàng, và ghi chú của khách hàng.

@step Bắt đầu làm món
Bấm **Đang làm** dưới trạng thái để mọi người biết đơn đang làm.

@step Hoàn tất đơn
Bấm **Xong** khi đã giao món, hoặc **Huỷ** nếu cần.

@step Xem lại đơn cũ
Bấm **Tất cả** để xem đơn những ngày trước.
:::

::: tip Mở đơn đầy đủ
Bấm số đơn để mở đơn đầy đủ trong WooCommerce, kèm thông tin thanh toán.
:::

## Các cột

| Cột | Nội dung |
|---|---|
| **Đơn** | Số đơn và giờ đặt (kèm ngày ở tab Tất cả) |
| **Hình thức** | Ví dụ "Ăn tại bàn · bàn 5 · tên nhà hàng" |
| **Món** | Số lượng và tên món, kèm ghi chú của khách nếu có |
| **Khách hàng** | Họ tên và số điện thoại |
| **Tổng** | Tổng tiền và phương thức thanh toán |
| **Trạng thái** | Nhãn trạng thái WooCommerce và các nút chuyển trạng thái |

Tab **Hôm nay** liệt kê đơn từ đầu ngày theo giờ của site (tối đa 200); tab **Tất cả** lấy 100 đơn gần nhất. Màu nhãn: xanh lá là đang làm, vàng là chờ, xanh dương là xong, đỏ là huỷ hoặc thất bại.

## Nút chuyển trạng thái

| Nút | Đưa đơn về trạng thái WooCommerce |
|---|---|
| **Đang làm** | Đang xử lý |
| **Xong** | Hoàn thành |
| **Huỷ** | Đã huỷ |

Mỗi nút chỉ hiện khi đơn chưa ở trạng thái đó; đơn đã xong không có nút **Đang làm**. Đổi xong, màn báo **Đã cập nhật.** và ghi chú vào đơn WooCommerce "Đổi ở màn Đơn gọi món". Việc gửi email cho khách do cài đặt email WooCommerce của bạn quyết định.

Nếu chưa có đơn, màn báo **Hôm nay chưa có đơn gọi món** hoặc **Chưa có đơn gọi món** (tab Tất cả).

Xem [Gọi món](dat-dich-vu-goi-mon) để cấu hình thực đơn, và [Cách thu tiền và điều kiện](dat-dich-vu-thanh-toan) về thanh toán.
