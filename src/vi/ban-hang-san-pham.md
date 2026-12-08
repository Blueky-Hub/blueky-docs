---
title: Sản phẩm và mã nhúng để khách tự mua
nav_title: Mã nhúng sản phẩm
description: Khai báo sản phẩm bán một lần hoặc theo kỳ, đặt mã nhúng [bk_buy] hoặc [bk_subscribe] lên trang để khách tự mua hay đăng ký và trả bằng QR.
---

Mục **Sản phẩm** (Blueky → Bán hàng → Sản phẩm) là nơi bạn khai báo thứ bạn bán: tên, giá, bán một lần hay thu theo kỳ. Có sản phẩm rồi, bạn đặt mã nhúng lên trang để khách tự mua, hoặc chọn nó khi tạo yêu cầu cho một khách.

## Cách dùng

::: steps
@step Thêm sản phẩm
Bấm **Thêm sản phẩm**, nhập tên, giá, và chọn bán một lần hay thu theo kỳ.

@step Tuỳ chọn định kỳ
Với sản phẩm định kỳ: chu kỳ, số kỳ, phí một lần, dùng thử, quyền khi còn hạn.

@step Bán trên trang
Sao chép **Mã nhúng** vào khối Shortcode trên trang: khách mua hoặc đăng ký ngay tại đó.

@step Hoặc thu một khách
Ở [Tạo yêu cầu thanh toán](ban-hang-tao-yeu-cau) hoặc Báo giá, chọn sản phẩm để điền sẵn tên và giá.
:::

::: tip
Đổi giá không ảnh hưởng khoản thanh toán và thuê bao đã có.
:::

## Danh sách sản phẩm

Có bộ lọc **Mọi sản phẩm**, **Một lần**, **Định kỳ** và nút **Thêm sản phẩm**. Các cột:

| Cột | Nội dung |
|---|---|
| **Sản phẩm** | Tên, kèm mô tả ngắn |
| **Kiểu** | **Một lần** hoặc **Định kỳ** |
| **Giá** | Giá; sản phẩm định kỳ hiện giá mỗi kỳ và quyền đi kèm |
| **Khách hàng** | Một lần: số lượt đã trả. Định kỳ: số thuê bao đang dùng |
| **Mã nhúng** | Mã dán lên trang, ví dụ `[bk_buy product="12"]` hoặc `[bk_subscribe plan="12"]` |
| **Trạng thái** | **Đang bán** hoặc **Ngừng bán** |

## Form sản phẩm

| Ô | Việc làm |
|---|---|
| **Kiểu bán** | **Một lần**: khách trả một lần. **Định kỳ**: mỗi kỳ một link thanh toán, trả là gia hạn |
| **Tên sản phẩm** | Bắt buộc |
| **Mô tả ngắn** | Hiện ở danh sách |
| **Giá (VND)** | Định kỳ thì là giá mỗi kỳ |
| **Chu kỳ** | Mỗi N ngày, tuần, tháng hoặc năm (1 đến 365). Chỉ sản phẩm định kỳ |
| **Số kỳ** | 0 là đến khi huỷ (tối đa 999) |
| **Phí một lần** | Chỉ cộng vào kỳ đầu, ví dụ phí khởi tạo |
| **Dùng thử (ngày)** | Số ngày dùng thử miễn phí (0 đến 365) |
| **Cấp vai trò** | Khách có tài khoản và vai trò này khi thuê bao còn hạn, hết hạn thì gỡ. **— Không cần tài khoản —** cho dịch vụ không cần tài khoản |
| **Đang bán** | Đánh dấu **Khách mua được trên site** |

Bấm **Lưu sản phẩm**. Nút **Xoá** hỏi lại; khoản thanh toán và thuê bao đã có vẫn giữ nguyên. Addon khác có thể thêm ô riêng vào form sản phẩm định kỳ.

::: caution Vai trò chỉ cho quyền thấp
Danh sách **Cấp vai trò** không có quản trị viên và mọi vai trò có quyền cấp quản trị (sửa code, quản lý người dùng, xuất nhập nội dung…). Thuê bao chỉ gỡ vai trò do chính nó thêm, và giữ lại nếu khách còn thuê bao khác cùng vai trò đang dùng.
:::

## Mã nhúng trên trang

Dán mã vào khối **Shortcode**:

- `[bk_buy product="ID"]`: form mua cho sản phẩm bán một lần, nút **Mua ngay**.
- `[bk_subscribe plan="ID"]`: form đăng ký cho sản phẩm định kỳ, nút **Đăng ký** (hoặc **Bắt đầu dùng thử** nếu có dùng thử). Hiện giá, phí một lần và số ngày dùng thử.

Cả hai nhận thêm `button="…"` để đổi chữ trên nút. Dán nhầm loại thì site tự dùng form đúng loại. Form hỏi **Họ tên**, Email, **Điện thoại**; gửi xong khách được chuyển tới trang thanh toán (hoặc trang thuê bao nếu có dùng thử). Quản trị viên thấy lời báo khi sản phẩm không tồn tại hoặc đang **Ngừng bán**; khách thì không thấy form.

Về giới hạn và bảo vệ:

- Mỗi địa chỉ IP được thử 10 lần mỗi giờ và mỗi email 5 lần mỗi giờ; quá thì báo "Bạn đã thử quá nhiều lần. Thử lại sau ít phút.".
- Mỗi email hoặc tài khoản chỉ dùng thử một sản phẩm một lần; lần sau thu kỳ đầu luôn. Địa chỉ Gmail viết có hay không có dấu chấm (`a.b@gmail.com` và `ab@gmail.com`) tính là một email.
- Sản phẩm có vai trò: nếu email đã có tài khoản, khách phải đăng nhập mới đăng ký được. Nếu site tắt "Ai cũng có thể đăng ký", khách mới được tạo tài khoản sau khi trả kỳ đầu, và muốn dùng thử phải đăng nhập trước.

## Bước tiếp theo

Xem thuê bao khách vừa đăng ký ở [Quản lý thuê bao](ban-hang-thue-bao) và khách mua ở [Khách hàng](ban-hang-khach-hang). Muốn biết khách thấy gì sau khi gửi form, đọc [Khách nhận gì](ban-hang-khach-nhan-gi).
