---
title: "Cấu trúc trang: sắp xếp trang theo vai trò"
nav_title: Cấu trúc trang
slug: how-to-create-and-design-pages
description: Xem mọi trang của site trong một cây kéo thả, chia thành Trang lõi và ba nhóm Biết, Tin, Yêu, rồi thêm, lồng và xuất bản trang tại chỗ.
---

**Cấu trúc trang** cho bạn thấy toàn bộ trang của site trên một màn hình, xếp theo vai trò trong phễu bán hàng. Bạn kéo để đổi chỗ, lồng trang con, thêm trang mới và xuất bản mà không phải mở từng trang một.

## Mở màn Cấu trúc trang

Cây trang không còn là mục trên thanh bên (thanh bên chỉ có danh sách **Trang** để viết và sửa). Mở cây bằng địa chỉ `admin.php?page=blueky&view=pages`. Màn hình có tên **Cấu trúc trang**. Trên thanh trên có nút **Chế độ xem** (chứa **Danh sách dạng bảng**), **Hoàn tác**, **Làm lại** và **Lưu** (Ctrl+S). Nút (?) **Cách sắp xếp cây** nhắc lại cách kéo thả.

Nếu site dùng Blueky Languages, phía trên cây có thanh **Tất cả · EN · VI**. Chọn **Tất cả** để mỗi trang chỉ chiếm một dòng, bản dịch hiện thành chip ngôn ngữ; chọn một ngôn ngữ để chỉ xem trang của ngôn ngữ đó.

## Bốn nhóm trang có sẵn

Trang được chia thành bốn khung cố định. Bạn không tạo, đổi tên hay đổi thứ tự khung được, chỉ kéo trang vào khung phù hợp.

| Nhóm | Dành cho |
|---|---|
| **Trang lõi** | Trang chủ, blog, chính sách, giỏ hàng… |
| **Biết · Thu hút** | Trang đích, chủ đề, quà tặng |
| **Tin · Thuyết phục** | Giới thiệu, đánh giá, câu chuyện, liên hệ |
| **Yêu · Chốt đơn** | Trang bán, bảng giá, đặt chỗ |

Trang chưa được xếp vào nhóm nào nằm trong khung **Chưa thuộc nhóm nào**. Trang mà WordPress hoặc WooCommerce đang dùng vào việc riêng tự vào **Trang lõi** cho tới khi bạn kéo đi nơi khác. Kéo một trang gốc sang khung khác là đổi nhóm của nó; trang con đi theo trang cha.

## Cách dùng

::: steps
@step Tìm trang
Tìm trong cây, hoặc mở **Danh sách dạng bảng** để lọc theo trạng thái và tìm theo tiêu đề.

@step Thêm trang
Gõ tiêu đề vào ô **Thêm trang…** ở cuối khung rồi bấm **Thêm**. Trang mới là bản nháp. Muốn thêm trang con, mở menu **⋯** (**Thao tác khác**) trên dòng của trang cha, chọn **Trang con**, gõ tiêu đề rồi nhấn Enter.

@step Sửa hoặc xem
Bấm tiêu đề (hoặc nút bút chì) để mở ngăn [Sửa nhanh](noi-dung-sua-nhanh). Nút **Xem** hoặc **Xem trước** mở trang ở tab mới.

@step Xuất bản khi đã xong
Trang nháp có nút **Xuất bản** ngay trên dòng. Bạn có thể xuất bản tại chỗ mà không cần mở trình soạn thảo.
:::

## Đọc một dòng trong cây

Mỗi dòng gồm tay kéo, mũi tên thu gọn hoặc mở rộng, tiêu đề, nhãn trạng thái, chip ngôn ngữ và cụm nút thao tác.

- **Nhãn vai trò** hiện cạnh tiêu đề khi trang đang giữ việc riêng: **Trang chủ**, **Trang Blog**, **Chính sách riêng tư**, **Cửa hàng**, **Giỏ hàng**, **Thanh toán**, **Tài khoản**, **Điều khoản**.
- **Chip ngôn ngữ**: có bản dịch thì bấm để mở bản đó; còn thiếu thì chip nét đứt, bấm để tạo bản dịch nháp.
- Các nút trên dòng và menu **⋯** được mô tả ở [Sửa nhanh một trang hoặc bài](noi-dung-sua-nhanh).

::: caution Trang đang giữ việc riêng
Đổi đường dẫn hoặc xoá trang có nhãn vai trò sẽ ảnh hưởng cả site: khi xoá, Blueky nhắc rằng trang này đang là trang chủ, giỏ hàng hay trang tương ứng.
:::

## Bước tiếp theo

Học cách [kéo thả để sắp xếp cây](noi-dung-sap-xep), hoặc dùng [Danh sách dạng bảng](noi-dung-bang) khi cần xử lý nhiều trang một lúc.
