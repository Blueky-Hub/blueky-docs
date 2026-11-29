---
title: Sửa mục menu, thêm liên kết và Mega menu
nav_title: Mục menu và Mega menu
description: Thêm trang, bài, chuyên mục và liên kết vào menu, kéo để đổi thứ tự hoặc tạo mục con, đổi nhãn tại chỗ và dựng Mega menu nhiều cột với Blocksy.
---

Sau khi có menu, phần việc chính là thêm mục và xếp thứ tự. Mọi thay đổi chỉ nằm trên trình duyệt cho tới khi bạn bấm **Lưu** (Ctrl+S), nên bạn thử thoải mái và có thể quay lại.

## Thêm mục vào menu

::: steps
@step Mở khung thêm
Bấm **+ Thêm mục** dưới danh sách. Một khung có các tab **Trang**, **Bài viết**, **Chuyên mục**, **Trang lưu trữ** và **Liên kết**.

@step Chọn mục
Ở các tab đầu, tìm bằng ô **Tìm** rồi chọn một hoặc nhiều mục. Mục đã có trong menu ghi **đã có**. Tab **Trang lưu trữ** báo "Site chưa có trang lưu trữ nào để thêm" nếu site không có.

@step Thêm vào menu
Bấm **Thêm vào menu** (hoặc **Thêm n mục vào menu** khi chọn nhiều). Với liên kết tự nhập, dán **Địa chỉ** (`https://…` hoặc `/trang/`), nhập nhãn rồi bấm **Thêm liên kết**.
:::

Site chạy Blueky Languages còn có nút **Nút chuyển ngôn ngữ**: thêm một mục để khách đổi ngôn ngữ ngay trên menu.

## Sửa và dời từng mục

Mỗi dòng gồm tay kéo, biểu tượng loại mục (trang, bài, chuyên mục, lưu trữ, liên kết), nhãn, đường dẫn rút gọn và cụm nút.

- **Kéo tay kéo** để dời mục; kéo sang phải để thành mục con. Với bàn phím, đứng trên tay kéo và dùng các phím mũi tên: lên xuống dời chỗ, phải thành mục con, trái ra ngoài một cấp.
- **Bấm nhãn** để đổi nhãn tại chỗ. Với liên kết tự nhập còn sửa được **Địa chỉ**. Bấm **Xong** để chốt.
- **Mở** (mũi tên ra ngoài) mở liên kết của mục ở tab mới để kiểm tra.
- Menu **⋯** (**Thêm thao tác**) có **Dời lên**, **Dời xuống**, **Thành mục con**, **Ra ngoài một cấp** và **Gỡ khỏi menu**. Các lệnh này giúp dời mục khi không kéo được, ví dụ trên điện thoại.
- **Tab mới**: công tắc nhỏ mở liên kết của mục ở tab mới. Công tắc chỉ hiện khi bạn đã bật **Mục menu mở tab mới** trong **Cài đặt** › **Dọn WordPress**.

Thanh trên có **Hoàn tác** (Ctrl+Z), **Làm lại** (Ctrl+Shift+Z) và **Lưu** (Ctrl+S). Trạng thái hiện **Có thay đổi chưa lưu**, **Đang lưu…** rồi **Đã lưu**. Nếu lưu lỗi, màn báo "Chưa lưu được" và giữ nguyên thay đổi.

::: note Giới hạn và quy tắc lưu
Một menu lưu tối đa 300 mục. Mục bị gỡ khỏi danh sách sẽ bị xoá khỏi menu khi lưu. Mục cũ giữ nguyên class, tab mở và mô tả đã có; mục trang và chuyên mục luôn lấy loại và ID từ dữ liệu của site, không tin dữ liệu từ trình duyệt.
:::

## Mega menu (giao diện Blocksy)

Khi site dùng giao diện Blocksy và đã bật tiện ích Mega menu, menu **⋯** của mỗi mục có thêm **Mega menu, nhãn nổi bật** (mục cấp đầu) hoặc **Kiểu hiện, nhãn nổi bật** (mục con).

| Tuỳ chọn | Làm gì |
|---|---|
| **Mega menu** | Bật để mục cấp đầu mở một khung rộng, các mục con xếp thành cột |
| **Số cột** | Số cột của khung |
| **Độ rộng** | **Theo khung trang**, **Toàn màn hình** hoặc **Tự đặt** |
| **Nội dung cũng tràn màn hình** | Cho nội dung bên trong cũng rộng hết màn hình |
| **Mục hiện là** | **Liên kết**, **Tiêu đề cột** hoặc **Ẩn** |
| **Nhãn nổi bật** | Chữ nhỏ cạnh mục, ví dụ "Mới" hay "Hot"; để trống thì không hiện |

Đặt một mục con là **Tiêu đề cột** để đặt tên cho từng cột. Dòng mục cấp đầu có chip "Mega · n cột" khi đã bật. Ngoài ra, với Blocksy, menu **⋯** còn có lệnh mở màn menu của WordPress đúng mục đó, nơi giao diện đặt icon và màu: **Icon, màu** khi đã có Mega menu, hoặc **Mega menu, icon, nhãn** khi chưa có.

## Bước tiếp theo

Quay lại [Menu](noi-dung-menu) để chọn chỗ hiện, hoặc xem [Cấu trúc trang](noi-dung-trang) để sắp lại trang trước khi đưa vào menu.
