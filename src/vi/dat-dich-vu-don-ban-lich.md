---
title: Đơn đặt bàn, lịch hẹn và cách xác nhận đơn
nav_title: Xác nhận đơn
description: Xem đơn đặt bàn, lịch tư vấn và đơn tour không qua WooCommerce theo ngày, lọc theo loại hoặc trạng thái, rồi xác nhận, huỷ hoặc chốt đơn.
---

Màn đặt chỗ gom mọi yêu cầu gửi từ form đặt bàn và lịch tư vấn (và đơn tour của site không có WooCommerce) vào một danh sách theo ngày. Bạn xác nhận hoặc huỷ từng đơn; người đặt nhận email báo ngay.

## Mở màn

Vào **Blueky → Bán hàng** và chọn mục đặt chỗ. Tên mục đổi theo các loại đang bật:

| Đang bật | Tên mục |
|---|---|
| Chỉ Nhà hàng | **Đặt bàn** |
| Chỉ Lịch tư vấn | **Lịch hẹn** |
| Nhà hàng và Lịch tư vấn | **Đặt bàn & lịch hẹn** |
| Có đặt tour trực tiếp (site không có WooCommerce) | **Đơn đặt chỗ** (mục chỉ có một loại thì tên là **Đơn đặt tour**) |

Khi chỉ có một loại, mục này gom vào mục của loại đó. Trên **Tổng quan** của Blueky có thẻ tóm tắt: số đơn hôm nay, sắp tới và chờ xác nhận.

## Cách dùng

::: steps
@step Xem yêu cầu mới
Đơn sắp tới xếp theo ngày; đơn mới có nhãn **Chờ xác nhận**.

@step Lọc khi cần
Chọn loại, trạng thái hoặc **Tất cả**, rồi bấm **Lọc**.

@step Xác nhận hoặc huỷ
Bấm **Xác nhận** hoặc **Huỷ**; người đặt nhận email báo ngay.

@step Chốt đơn
Sau buổi hẹn, bấm **Hoàn tất** hoặc **Không đến**.
:::

::: tip Liên hệ nhanh
Bấm số điện thoại hoặc email trong đơn để liên hệ người đặt ngay.
:::

## Bộ lọc

| Bộ lọc | Lựa chọn |
|---|---|
| Loại | **Mọi loại**, hoặc một loại đang bật |
| Trạng thái | Mặc định **Chờ + đã xác nhận** (hoặc **Mọi trạng thái** khi xem tất cả), hoặc một trạng thái cụ thể |
| Thời gian | **Sắp tới** (mặc định), **Hôm nay**, **Tất cả (ngày mới nhất trước)** |

Danh sách hiện tối đa 300 đơn. Không có đơn khớp thì màn báo **Không có đơn nào khớp bộ lọc** kèm nút **Bỏ lọc**.

## Các cột

| Cột | Nội dung |
|---|---|
| **Giờ** | Giờ đặt; mỗi ngày có một dòng tiêu đề riêng |
| **Người đặt** | Tên, số điện thoại và email (bấm để gọi hoặc gửi thư) |
| **Chi tiết** | Tên nhà hàng hoặc dịch vụ, số khách; với lịch tư vấn là hình thức và chủ đề; với đơn tour là các dòng chi tiết |
| **Ghi chú** | Lời khách ghi |
| **Trạng thái** | Nhãn trạng thái, số tiền trả trước và đã trả hay chưa, và các nút chuyển trạng thái |

## Trạng thái và nút chuyển

| Trạng thái | Các nút có |
|---|---|
| **Chờ xác nhận** | **Xác nhận**, **Huỷ** |
| **Đã xác nhận** | **Hoàn tất**, **Không đến**, **Huỷ** |
| **Hoàn tất** | **Xác nhận** (mở lại) |
| **Không đến** | **Xác nhận** |
| **Đã huỷ** | **Về chờ xác nhận** |

- Chỉ **Xác nhận** và **Huỷ** gửi email cho người đặt. Các trạng thái khác không gửi email.
- Bấm **Huỷ** hoặc **Không đến** thì hệ thống hỏi lại trước khi làm.
- Đơn **Chờ xác nhận**, **Đã xác nhận** là đơn đang giữ chỗ. Đơn huỷ, hoàn tất hoặc không đến nhả chỗ.
- Đơn chờ trả trước quá hạn giữ chỗ nhả chỗ ngay, rồi tự huỷ sau đó mà không gửi email cho khách.

## Đơn tour của site không có WooCommerce

Loại **Tour** hiện trong bộ lọc loại khi site không có WooCommerce. Cột **Chi tiết** của đơn tour liệt kê các dòng: ngày khởi hành, loại tour, người lớn, trẻ em, điểm đón, dịch vụ thêm, tổng giá tour, số trả trước và số còn lại. Nếu đơn có trả trước, số tiền kèm link mở khoản thanh toán trong Blueky Lite.

Xem thêm [Form đặt bàn và lịch hẹn](dat-dich-vu-form-ban-lich), [Email gửi đi](dat-dich-vu-email) và [Cách thu tiền và điều kiện](dat-dich-vu-thanh-toan).
