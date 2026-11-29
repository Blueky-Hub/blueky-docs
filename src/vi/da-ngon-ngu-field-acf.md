---
title: "Field ACF: dịch riêng hay dùng chung"
nav_title: Field ACF
description: Chọn cho từng field ACF là mỗi ngôn ngữ một bản chữ riêng hay giống nhau ở mọi ngôn ngữ như giá, ngày, ảnh; biết điều gì bị ghi đè khi lưu.
---

Nếu site dùng ACF, mục **Nâng cao** ở trang **Đa ngôn ngữ** có bảng **Field ACF**. Mỗi field cấp đầu của các nhóm field gắn với loại nội dung đang dịch chọn một trong hai chế độ. Không có ACF hoặc không có nhóm field thì bảng không hiện.

## Hai chế độ

| Nhãn | Ý nghĩa | Hợp với |
|---|---|---|
| **Mỗi tiếng một bản** | Mỗi ngôn ngữ giữ chữ của mình | Tiêu đề phụ, mô tả, văn bản |
| **Giống nhau ở mọi tiếng** | Sửa ở một tiếng thì mọi bản dịch đổi theo | Giá, ngày, ảnh, số |

Khi bạn chưa chọn, addon dùng mặc định theo loại field. Các loại dùng chung mặc định: số, khoảng số, đúng/sai, ngày, giờ, ảnh, thư viện ảnh, tệp, danh sách chọn, ô tick, nút radio, nhóm nút, màu, bản đồ Google, email, url và oEmbed. Mọi loại còn lại, kể cả chữ và field trỏ tới bài khác, mặc định là **Mỗi tiếng một bản**. Các loại chỉ để bố cục (tab, ghi chú, accordion) không có giá trị nên không nằm trong bảng.

Bảng ghi **Field** (tên và mã), **Loại** và **Ở mỗi tiếng**. Các dòng của repeater và field con của group đi theo field cha.

::: caution Giá trị bị chép đè
Field đặt **Giống nhau ở mọi tiếng** sẽ chép giá trị của bản chính đè lên mọi tiếng khác ở lần lưu tới. Nội dung đã dịch trong field đó sẽ bị thay.
:::

## Cách dùng

::: steps
@step Mở Nâng cao
Ở trang **Đa ngôn ngữ**, mở mục **Nâng cao** và tìm **Field ACF**.

@step Chọn chế độ cho từng field
Đổi ô chọn **Ở mỗi tiếng** của field.

@step Bấm Lưu
Từ lần lưu bài kế tiếp, field dùng chung được đồng bộ giữa các bản cùng nhóm.
:::

## Liên quan đến giá và Booking

Giá, mùa và đặt cọc của tour có ô riêng ở [nội dung có bản dịch](da-ngon-ngu-noi-dung), không cần chỉnh bằng ACF. Khi tạo bản dịch bằng [hộp Ngôn ngữ](da-ngon-ngu-ban-dich), các field ACF được chép từ bản gốc trước, rồi bạn dịch phần chữ.
