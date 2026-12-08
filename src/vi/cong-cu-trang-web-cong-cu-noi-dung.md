---
title: Nhân bản trang, bài và thay tệp trong Thư viện
nav_title: Nhân bản và thay tệp
description: Bật Nhân bản trang, bài để tạo bản nháp từ nội dung có sẵn, và Thay tệp trong Thư viện để đổi tệp mà vẫn giữ ID và link.
---

Khung **Công cụ nội dung** của [Dọn WordPress](cong-cu-trang-web-don-wordpress-tong-quan) có hai công tắc: **Nhân bản trang, bài** để tạo nhanh một bản nháp từ trang đã có, và **Thay tệp trong Thư viện** để đổi tệp ảnh mà không phải sửa lại mọi chỗ đang dùng.

## Nhân bản trang, bài

::: steps
@step Bật công tắc
Vào **Cài đặt → Nâng cao → Dọn WordPress**, khung **Công cụ nội dung**, chọn **Nhân bản trang, bài** rồi bấm **Lưu**.

@step Bấm Nhân bản
Nút **Nhân bản** xuất hiện ở hàng thao tác của danh sách Trang và Bài viết, trên thanh quản trị khi bạn đang sửa hoặc xem một trang, trong khung **Đăng** của màn sửa, và trong cây Trang, Bài viết của Blueky.

@step Sửa bản sao
Blueky tạo bản nháp có tên "<tên gốc> (bản sao)" và mở thẳng màn sửa của nó.
:::

Bản sao giữ nội dung, tóm tắt, ảnh đại diện, chuyên mục, thẻ, thứ tự, trang cha và các trường tuỳ chỉnh (kể cả SEO). Không được chép sang:

- liên kết bản dịch (bản sao tự thành một nhóm riêng, không làm trang gốc nối nhầm; ngôn ngữ của trang gốc vẫn được giữ),
- link xem trước, khoá sửa, đường dẫn cũ và canonical tự đặt,
- mọi trường có tên kết thúc bằng khoá, token, bí mật hoặc mã băm của plugin khác.

Bạn nhân bản được khi sửa được bài gốc và có quyền tạo bài cùng loại; tệp đính kèm và mục menu không nhân bản. Nếu bạn không đọc được trang cha (ví dụ trang riêng tư của người khác), bản sao nằm ở gốc.

## Thay tệp trong Thư viện

Công tắc **Thay tệp trong Thư viện** thêm nút **Thay tệp** vào chi tiết từng tệp trong Thư viện của Blueky. Tệp mới giữ nguyên ID và link, ảnh thu nhỏ được tạo lại, bộ nhớ đệm LiteSpeed của các link đó được xoá. Dùng khi bạn có bản ảnh mới mà các trang đã chèn ảnh cũ không phải sửa.

::: caution Tệp gốc bị ghi đè
Khi bạn xác nhận thay, tệp cũ bị ghi đè và không lấy lại được. Giữ một bản sao ở máy nếu cần.
:::

## Tiếp theo

Muốn gửi bản nháp vừa nhân bản cho khách xem, đọc [Link xem trước và bài lỡ lịch](cong-cu-trang-web-xuat-ban). Các công tắc khác của khung nằm ở [Dọn WordPress: các công tắc](cong-cu-trang-web-don-wordpress-tong-quan).
