---
title: Bật loại đặt chỗ trong Cài đặt đặt chỗ
nav_title: Bật loại đặt chỗ
description: Tích loại đặt chỗ site nhận, bật tắt từng chức năng và chọn tuỳ chọn thanh toán tour. Menu và loại bài tự hiện hoặc ẩn theo lựa chọn của bạn.
---

**Cài đặt đặt chỗ** là nơi bạn quyết định site nhận những loại đặt chỗ nào. Mỗi loại bạn tích sẽ tạo loại bài và nhóm ô nhập riêng; tắt một loại chỉ ẩn nó đi, bài và đơn cũ vẫn giữ nguyên.

## Mở Cài đặt đặt chỗ

Trang này không có mục riêng trên thanh bên. Có ba cách mở, chỉ người quản trị mở được:

- **Blueky → Cài đặt → Addon Blueky**, cột **Trang** của Blueky Booking.
- Link nhỏ **Cài đặt đặt chỗ** ở đầu các màn đặt chỗ: Lịch đặt tour, Đơn đặt bàn và lịch hẹn, Đơn gọi món.
- Link **Cài đặt đặt chỗ** trên trang sửa nhóm ô nhập của Tour trong ACF.

## Cách dùng

::: steps
@step Tích loại đặt chỗ
Chọn mọi loại site nhận: **Tour**, **Nhà hàng**, **Lịch tư vấn**. Chọn được nhiều loại cùng lúc.

@step Chọn chức năng
Dưới mỗi loại, bỏ tích chức năng bạn không dùng. Chức năng thêm về sau mặc định bật.

@step Chọn tuỳ chọn thanh toán tour
Tích cọc cố định, khách chọn mức cọc, trả khi đi tour, phụ thu, giá theo mùa, giảm đặt sớm hoặc phí. Ô của chúng hiện ở tab **Thanh toán thêm** của từng tour. Xem [Tuỳ chọn thanh toán thêm](dat-dich-vu-tour-thanh-toan-them).

@step Bấm Lưu
Các mục tương ứng hiện hoặc ẩn trên thanh bên. Sau khi lưu có link **Thêm: …** cho từng loại vừa bật.

@step Sửa ô nhập tour trong ACF (tuỳ chọn)
Ở mục **Trường nhập của Tour**, bấm **Sửa trong ACF** để đổi nhãn, sắp xếp, thêm hoặc xoá ô. Xem [Trường nhập của Tour](dat-dich-vu-tour-truong-nhap).

@step Thêm bài
Tạo mỗi nhà hàng hoặc dịch vụ một bài; form đặt chỗ tự hiện.
:::

## Các loại và chức năng

| Loại | Chức năng bật tắt được | Loại bài tạo ra |
|---|---|---|
| **Tour** | **Đặt tour** (form đặt tour trên bài tour, lịch đặt tour), **Báo giá & hoá đơn** | Tour (chỉ tạo khi site chưa có loại bài `tour`) |
| **Nhà hàng** | **Đặt bàn** (form đặt bàn cạnh mỗi nhà hàng), **Gọi món** (thực đơn có giỏ hàng, thanh toán qua WooCommerce) | Nhà hàng (`bk_restaurant`) |
| **Lịch tư vấn** | Không có chức năng con | Dịch vụ tư vấn (`bk_consult`) |

Chưa lưu lần nào thì site chỉ bật loại Tour, để các site đang bán tour không đổi gì.

::: note Khi thiếu WooCommerce
Dưới **Nhà hàng** có dòng **Gọi món cần WooCommerce**. Dưới **Tour** có dòng giải thích: không có WooCommerce thì bảng giá nhập ngay trên bài tour, khách trả bằng QR qua Blueky Lite (nếu Blueky Lite tắt, khách gửi yêu cầu đặt tour).
:::

## Hiện form trên site

Bài Nhà hàng và Dịch vụ tư vấn tự hiện form đặt chỗ cạnh nội dung. Muốn đặt form ở trang khác, dùng shortcode `[bk_reservation id="123"]`. Xem [Form đặt bàn và lịch hẹn](dat-dich-vu-form-ban-lich).

Khi bạn bật, tắt loại hoặc đổi loại bài, addon tự làm mới đường dẫn một lần để địa chỉ bài mới không bị lỗi 404. Địa chỉ mặc định của bài nhà hàng là `/nha-hang/…` và bài tư vấn là `/tu-van/…` khi site dùng tiếng Việt; site dùng ngôn ngữ khác thì là `/restaurant/…` và `/consultation/…`.

Tiếp theo, tạo bài đầu tiên trong [Bài tour và nội dung trang tour](dat-dich-vu-tour-bai-tour) hoặc [Nhà hàng: giờ mở cửa và sức chứa](dat-dich-vu-nha-hang).
