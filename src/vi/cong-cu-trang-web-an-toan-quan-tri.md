---
title: Mặc định an toàn và quản trị gọn
nav_title: Mặc định an toàn
description: Tắt bình luận, giới hạn bản sửa, gọn thanh trên cùng, bảng tin và thêm cột Đăng nhập lần cuối, Ngày đăng ký vào danh sách Người dùng.
---

Ba khung đầu của [Dọn WordPress](cong-cu-trang-web-don-wordpress-tong-quan) làm khu quản trị gọn hơn và hạn chế dữ liệu thừa: **Mặc định an toàn**, **Quản trị gọn** và **Danh sách người dùng**. Bạn bật từng công tắc rồi bấm **Lưu** ở cuối trang.

## Cách dùng

::: steps
@step Mở Dọn WordPress
Vào **Cài đặt → Nâng cao → Dọn WordPress**.

@step Bật công tắc cần dùng
Chọn trong ba khung ở bảng dưới. Số bản sửa nhập vào ô nhỏ cạnh **Giới hạn bản sửa**.

@step Bấm Lưu
Thay đổi có hiệu lực ngay ở lần tải trang quản trị kế tiếp.
:::

## Mặc định an toàn

| Công tắc | Việc nó làm |
|---|---|
| **Tắt bình luận** | Đóng bình luận và pingback ở mọi loại nội dung, ẩn menu Bình luận và mục Thảo luận trong Cài đặt, chặn gửi bình luận, đưa trang Bình luận về Bảng tin. Bình luận đã có vẫn được giữ, không bị xoá; tắt công tắc là dùng lại được. |
| **Giới hạn bản sửa** | Mỗi trang, bài chỉ giữ số bản sửa mới nhất (ô **Số bản sửa giữ lại**, từ 1 đến 100, mặc định 10). Bản cũ hơn bị xoá khi lưu và không khôi phục được. |

::: caution Bản sửa cũ không lấy lại được
Đặt số nhỏ là bạn chấp nhận mất lịch sử sửa của các bài dài. Cân nhắc trước khi giảm.
:::

## Quản trị gọn

| Công tắc | Việc nó làm |
|---|---|
| **Gọn thanh trên cùng** | Bỏ logo WordPress, ô tên site, Cập nhật, Bình luận, Thêm mới, chữ "Xin chào" trước tên (giữ tên và Đăng xuất) và mục SEOPress. |
| **Ẩn tab Trợ giúp** | Bỏ tab Trợ giúp ở góc trên bên phải các màn quản trị. |
| **Dọn bảng tin** | Bỏ các ô Chào mừng, Bản nháp nhanh, Hoạt động, Tổng quan nhanh, Tin WordPress, Tình trạng site và ô Analytics của SEOPress khỏi Bảng tin WordPress. |

## Danh sách người dùng

| Công tắc | Việc nó làm |
|---|---|
| **Cột Đăng nhập lần cuối** | Thêm cột **Đăng nhập lần cuối** vào danh sách Người dùng, sắp xếp được. Đăng nhập Google qua FluentAuth cũng được tính. Người chưa từng đăng nhập hiện dấu —. Giờ ASE đã ghi trước đó được chép sang. |
| **Cột Ngày đăng ký** | Thêm cột **Ngày đăng ký**, sắp xếp được. |

Ngày giờ ở hai cột hiện theo dạng ngày/tháng/năm giờ:phút.

## Lưu ý

- Mỗi công tắc có thể đang do ASE lo; khi đó nó nằm im cho đến khi bạn tắt bên ASE (xem [Dọn WordPress: các công tắc](cong-cu-trang-web-don-wordpress-tong-quan)).
- Cột **Đăng nhập lần cuối** chỉ ghi từ lúc công tắc được bật, nên người đăng nhập trước đó có thể chưa có giờ.

## Tiếp theo

Muốn trang đăng nhập và thanh quản trị mang thương hiệu của bạn, xem [Thương hiệu trong khu quản trị](cong-cu-trang-web-thuong-hieu-quan-tri).
