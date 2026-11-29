---
title: Lịch đặt tour: xem đơn theo ngày đi
nav_title: Lịch đặt tour
description: Xem đơn đặt tour dạng Lịch tháng hoặc Danh sách, lọc Sắp đi hay Tất cả đơn tour, mở đơn và xem số tiền còn phải thu sau cọc. Cần WooCommerce.
---

**Lịch đặt tour** xếp các đơn đặt tour theo ngày đi để bạn biết mỗi ngày có tour nào, bao nhiêu khách và khách còn nợ bao nhiêu. Màn này cần WooCommerce: đơn tour là đơn WooCommerce. Site không có WooCommerce thì xem đơn tour ở [Đơn đặt bàn và lịch hẹn](dat-dich-vu-don-ban-lich).

## Mở màn

Vào **Blueky → Bán hàng → Lịch đặt tour**. Mục chỉ hiện khi loại Tour và chức năng **Đặt tour** đang bật, và người dùng có quyền xem đơn WooCommerce. Trên **Tổng quan** của Blueky có thẻ tóm tắt số đơn sắp đi và ngày tour gần nhất.

## Cách dùng

::: steps
@step Chọn kiểu xem
**Lịch** xếp đơn theo ngày đi; **Danh sách** hiện đơn dạng bảng. Lựa chọn được nhớ riêng cho từng người dùng, mặc định là Lịch.

@step Chuyển tháng
Ở Lịch, bấm mũi tên **‹** và **›** để sang tháng khác, **Hôm nay** để quay lại.

@step Lọc danh sách
Ở Danh sách, chọn **Sắp đi** hoặc **Tất cả đơn tour**.

@step Mở một đơn
Bấm vào đơn để xem khách, điểm đón và dịch vụ thêm trong trang sửa đơn WooCommerce.

@step Xem tiền còn thu
Cột **Còn phải thu** cho biết khách còn phải trả bao nhiêu sau tiền cọc.
:::

::: tip Màu nhãn
Xanh là đã trả hoặc đang xử lý, vàng là chờ thanh toán hoặc tạm giữ, đỏ là huỷ hoặc hoàn tiền.
:::

## Kiểu Lịch

- Mỗi ô ngày hiện tối đa ba đơn; từ đơn thứ tư trở đi gom vào dòng **+N đơn nữa** bấm mở ra.
- Mỗi đơn hiện giờ khởi hành (nếu có), tên tour, số khách, tên người đặt và trạng thái. Đơn huỷ xếp cuối trong ngày.
- Đầu lịch có tổng **đơn · khách trong tháng** (không tính đơn huỷ).
- Dưới lịch có chú giải màu: **Đã trả / đang xử lý**, **Chờ thanh toán / tạm giữ**, **Huỷ / hoàn tiền**.
- Trên điện thoại, lịch chuyển thành danh sách theo ngày, chỉ gồm những ngày trong tháng có đơn.
- Nút **Mọi đơn WooCommerce** mở danh sách đơn đầy đủ của WooCommerce.

Lịch lấy tối đa 500 đơn mỗi lượt xem; chạm mức này màn báo **Chỉ hiện 500 đơn đầu tiên của lượt xem này** vì có thể còn đơn bị ẩn.

## Kiểu Danh sách

| Cột | Nội dung |
|---|---|
| **Đơn** | Số đơn, bấm để mở |
| **Ngày đi** | Ngày và giờ khởi hành. Tour giới hạn chỗ có thêm nhãn "đã đặt / chỗ mỗi chuyến" ở tab **Sắp đi** |
| **Người đặt** | Tên người trả tiền |
| **Tour** | Tên tour |
| **Tổng** | Tổng tiền đơn |
| **Còn phải thu** | Số còn lại sau cọc, hoặc dấu — |
| **Trạng thái** | Trạng thái đơn do WooCommerce đặt tên |

Tab **Sắp đi** chỉ gồm đơn có ngày đi từ hôm nay và chưa huỷ, thất bại hoặc hoàn tiền; tab **Tất cả đơn tour** lấy 100 đơn gần nhất có ngày đi.

::: note WooCommerce chưa bật
Nếu WooCommerce không chạy, Lịch báo **WooCommerce chưa bật nên không liệt kê được đơn tour. Lịch trống không có nghĩa là chưa có đơn.**
:::

Tiếp theo, đọc cách [Form đặt tour của khách](dat-dich-vu-tour-form) tạo ra các đơn này, hoặc lập [báo giá cho khách](dat-dich-vu-bao-gia-danh-sach) trước khi họ đặt.
