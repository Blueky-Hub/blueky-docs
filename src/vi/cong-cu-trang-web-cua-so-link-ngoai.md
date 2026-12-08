---
title: Cửa sổ giới thiệu trước khi mở link ra ngoài
nav_title: Cửa sổ link ngoài
description: Bật trang Link ra ngoài để hiện cửa sổ giới thiệu ngắn (là gì, giúp gì, tiếng gì) trước khi khách sang một tên miền khác, kèm nút Đăng nhập học viên.
---

Trang **Link ra ngoài** (một module của Blueky) cho bạn chọn vài tên miền, ví dụ trang khoá học hay trang thanh toán ở site khác. Khi khách bấm link tới những tên miền đó, một cửa sổ nhỏ giải thích nơi họ sắp tới, rồi mới mở tab mới. Trang này khác khung **Link ra ngoài** trong [Dọn WordPress](cong-cu-trang-web-link-ra-ngoai), vốn chỉ đổi cách mở link.

## Cách dùng

::: steps
@step Mở trang
Vào **Cài đặt → Nâng cao**, rồi chọn **Link ra ngoài** ở ô chọn đầu trang. Đầu trang có nhãn **Đang bật** hoặc **Đang tắt** và số cửa sổ, số tên miền đang có.

@step Bật module
Ở mục **Chung**, bật **Bật mô-đun**. Khi tắt, Blueky không nạp gì ở trang khách và link hoạt động như cũ.

@step Thêm một cửa sổ
Bấm **Thêm cửa sổ**, rồi điền các ô ở bảng dưới. Bấm **Lưu**.

@step Thử trên trang khách
Mở một trang có link tới tên miền bạn vừa khai và bấm vào link đó. Cửa sổ hiện ra trước, rồi nút bấm mở tab mới.
:::

## Các ô của một cửa sổ

| Nhãn | Ý nghĩa |
|---|---|
| **Khoá** | Tên ngắn bằng chữ không dấu, số, gạch ngang. Gắn lớp CSS hiện bên cạnh vào một mục menu (**Giao diện › Menu › Lớp CSS**) để mở cửa sổ này từ menu. |
| **Tên miền** | Mỗi dòng một tên miền. Thêm đường dẫn để thu hẹp (`example.com/hoc` chỉ khớp phần đó). Tên miền phụ cũng khớp. |
| **Nhãn** | Dòng nhỏ trên tiêu đề, ví dụ "Bạn sắp rời trang". |
| **Tiêu đề** | Tiêu đề của cửa sổ. |
| **Là gì** | Ý giới thiệu nơi khách sắp tới. Để trống ý nào thì ẩn ý đó. |
| **Giúp gì** | Ý nói nơi đó giúp được gì cho khách. |
| **Tiếng gì** | Ngôn ngữ của trang đích. |
| **Nút** | Chữ trên nút. Để trống: "Tiếp tục". |
| **Link nút** | Dùng khi cửa sổ mở từ mục menu hoặc nút không có link riêng. Bấm một link thì luôn đi tới đúng link đó. |
| **Đăng nhập học viên** | Người đã đăng nhập thấy mỗi khoá học, nhóm họ có một nút (FluentCommunity, do Blueky Lite hoặc Community cấp). Người chưa đăng nhập hoặc chưa có gì thì thấy nút ở trên. |
| **Xoá cửa sổ này khi lưu** | Tích rồi bấm **Lưu** để xoá. |

## Link ra ngoài khác

Công tắc **Link khác mở tab mới** (ở mục **Chung**) cho các link ra ngoài không thuộc cửa sổ nào cũng mở tab mới, kèm `noopener`. Link trong site luôn mở tại chỗ.

## Lưu ý

- Cửa sổ chỉ hiện ở trang khách, không hiện trong khu quản trị.
- Cửa sổ giữ con trỏ bàn phím bên trong, nhấn Esc để đóng và trả con trỏ về chỗ vừa bấm.
- Lập trình viên và addon khác có thể thêm cửa sổ bằng code; những cửa sổ đó hiện trong ghi chú "Thêm bằng code" dưới danh sách.

## Bước tiếp theo

Xem [Link ra ngoài mở tab mới và thêm nofollow](cong-cu-trang-web-link-ra-ngoai) nếu bạn chỉ cần đổi cách mở link, hoặc [Tổng quan công cụ trang web](cong-cu-trang-web-tong-quan).
