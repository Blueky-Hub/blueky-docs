---
title: "Menu: tạo menu và chọn chỗ hiện trên site"
nav_title: Menu
description: Tạo menu mới, thêm sẵn các trang chính, bật chỗ hiện như đầu trang, chân trang hay điện thoại, và làm menu riêng cho từng ngôn ngữ.
---

Màn **Menu** của Blueky thay cho màn Giao diện › Menu của WordPress: một nơi để tạo menu, chọn menu nào hiện ở đâu và sửa từng mục. Trang này nói về việc tạo và gắn chỗ hiện; việc sửa mục nằm ở [Sửa mục menu và Mega menu](noi-dung-menu-muc).

## Mở màn Menu

Vào **Cài đặt** › **Menu**. Mô tả trên thẻ ghi: tạo menu, thêm trang và liên kết, chọn chỗ hiện menu. Bạn cần quyền chỉnh giao diện của site (quyền `edit_theme_options`).

Ở đầu màn có ô **Chọn menu**, hiện tên từng menu kèm số mục ("12 mục") và nơi đang hiện. Menu chưa hiện ở đâu thì ghi **chưa hiện ở đâu** và chữ màu xám. Menu đang hiện ở đầu trang mở trước. Chọn **Menu mới** để tạo.

## Cách dùng

::: steps
@step Chọn hoặc tạo menu
Mở **Chọn menu**, chọn một menu có sẵn, hoặc **Menu mới** (lần đầu là **Tạo menu đầu tiên**).

@step Đặt tên và thêm sẵn trang chính
Gõ **Tên menu** (gợi ý "Menu chính"). Giữ ô **Thêm sẵn các trang chính (n)** nếu muốn menu có ngay các trang cấp đầu của site, với trang con kèm theo (tối đa 12 trang cấp đầu, mỗi trang tối đa 8 trang con; trang chủ xếp trước và không kèm trang con). Giỏ hàng, thanh toán, tài khoản và chính sách bảo mật không được thêm sẵn.

@step Bật chỗ hiện
Ở khung **Menu này hiện ở đâu trên site?**, bật công tắc ở chỗ bạn muốn. Mỗi chỗ chỉ hiện một menu, nên bật vào chỗ đang có menu khác sẽ thay menu đó.

@step Bấm Tạo menu rồi thêm mục
Bấm **Tạo menu**, sau đó thêm và sắp xếp mục trong màn sửa menu.
:::

## Chỗ hiện của menu

Mỗi chỗ có công tắc và dòng trạng thái nhỏ: **Đang hiện menu này**, **Sẽ thay "tên menu" bằng menu này**, **Sẽ hiện menu này** hoặc **Chưa có menu**. Các chỗ phổ biến:

| Chỗ hiện | Ghi chú |
|---|---|
| **Đầu trang · menu chính** | Menu chính ở đầu trang |
| **Đầu trang · menu phụ** | Menu phụ ở đầu trang |
| **Chân trang** | Menu ở chân trang |
| **Menu trên điện thoại** | Menu riêng cho màn hình nhỏ |
| **Trang tài liệu · thanh trên** | Thanh trên của trang tài liệu |

Danh sách chỗ lấy từ giao diện đang dùng, nên tên và số chỗ có thể khác tuỳ theme. Menu đặt trong widget Menu ở chân trang cũng được tính là đang hiện. Với menu đã có, thay đổi chỗ hiện chỉ có hiệu lực sau khi bạn bấm **Lưu**. Dòng **Hiện ở:** phía trên danh sách mục cho biết menu đang hiện ở những đâu; menu chưa hiện ở đâu thì dòng đó nhắc chọn chỗ hiện.

## Menu theo ngôn ngữ

Khi site chạy Blueky Languages, phía trên màn sửa có thanh menu theo ngôn ngữ: tab của ngôn ngữ chính (ghi **chính**) và tab của từng ngôn ngữ đã có menu riêng. Bấm nút **+ Ngôn ngữ** rồi chọn một ngôn ngữ để tạo menu riêng cho nó: Blueky sao chép từ menu chính, liên kết trang và chuyên mục đổi sang bản dịch nếu có.

Ngôn ngữ chưa có tab riêng dùng menu chính, và liên kết trang tự đổi sang bản dịch khi hiển thị. Chỉ thêm tab khi ngôn ngữ đó cần mục khác. Nút **Xoá menu** kèm tên ngôn ngữ ở cuối tab đó chỉ làm ngôn ngữ ấy dùng lại menu chính.

## Đổi tên và xoá menu

Bấm vào tên menu ở đầu khung sửa (gợi ý **Đổi tên menu**) để đổi tên; hai menu không được trùng tên. Nút **Xoá menu** ở cuối khung hỏi xác nhận vì các mục (và bản ngôn ngữ khác) cũng bị xoá và không hoàn tác được.

::: caution Menu của site đã có khách
Đổi hoặc xoá menu trên site đang có khách truy cập có thể làm hỏng các liên kết cũ. Kiểm tra kỹ trước khi lưu.
:::

## Bước tiếp theo

Sang [Sửa mục menu và Mega menu](noi-dung-menu-muc) để thêm trang, liên kết và dựng menu nhiều cột, hoặc xem [Cấu trúc trang](noi-dung-trang) để biết trang nào nên đưa vào menu.
