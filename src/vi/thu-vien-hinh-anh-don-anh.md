---
title: Dọn ảnh không dùng khỏi Thư viện
nav_title: Dọn ảnh không dùng
description: Quét ảnh không còn nơi nào dùng, xem danh sách và dung lượng sẽ giải phóng, bỏ chọn ảnh muốn giữ rồi xoá hoặc chuyển vào thùng rác.
---

Chức năng **Dọn ảnh không dùng** tìm những ảnh nằm trong Thư viện nhưng không còn trang, bài hay cài đặt nào dùng, để bạn xoá bớt và giảm dung lượng. Nút này chỉ hiện với quản trị viên, trên thanh công cụ của tab **Ảnh**.

## Cách dùng

::: steps
@step Quét thử
Bấm **Dọn ảnh không dùng**. Hộp thoại báo **Đang kiểm mọi bài, trang, sản phẩm, cài đặt và giao diện…**. Lần quét này không xoá gì.

@step Xem kết quả
Hộp thoại ghi số ảnh không được dùng ở đâu cùng dung lượng, kèm lưới ảnh. Nếu không có ảnh thừa, bạn thấy **Ảnh nào cũng đang được dùng. Không có gì để dọn.**

@step Bỏ chọn ảnh muốn giữ
Mặc định mọi ảnh trong danh sách đều được chọn. Bấm vào ảnh để bỏ chọn, hoặc dùng **Chọn hết** và **Bỏ chọn hết**. Danh sách hiện tối đa 500 ảnh đầu; phần còn lại vẫn được tính vào ("+n ảnh nữa").

@step Xoá
Bấm nút **Xoá n ảnh**, đọc hộp xác nhận rồi đồng ý. Ảnh được xoá theo từng lô, kèm tiến trình **Đang xoá a/b…**.
:::

## Blueky coi một ảnh là "đang dùng" khi nào

Ảnh được giữ lại nếu tệp (bất kỳ cỡ nào) hoặc ID của nó xuất hiện ở một trong các nơi sau:

- nội dung hoặc tóm tắt của bất kỳ bài, trang, sản phẩm nào, kể cả bản nháp và thùng rác;
- ảnh đại diện, thư viện ảnh sản phẩm, trường ACF, ảnh chuyên mục;
- logo, biểu tượng site, widget, cài đặt giao diện;
- ảnh đại diện người dùng do plugin avatar lưu;
- bài, bình luận, space và hồ sơ của FluentCommunity (kể cả khi tệp đã chuyển lên R2 hoặc S3).

::: note Ảnh dùng ngoài site không dò được
Ảnh chỉ được dùng ngoài site này (trong email, bài mạng xã hội, site khác) sẽ bị tính là không dùng. Hãy bỏ chọn những ảnh đó trước khi xoá.
:::

## Xoá hay chuyển vào thùng rác

- Nếu site bật thùng rác cho thư viện (`MEDIA_TRASH`), hộp xác nhận ghi "Chuyển n ảnh vào thùng rác" và bạn khôi phục được.
- Nếu không, hộp xác nhận ghi "Xoá vĩnh viễn n ảnh" và **không khôi phục được**.
- Danh sách quét chỉ có hiệu lực 30 phút. Quá hạn, bạn nhận thông báo kết quả quét đã hết hạn và cần quét lại.
- Blueky chỉ xoá ảnh nằm trong danh sách vừa quét và bạn đã xem; một ảnh đã dọn không thể gửi lại lần thứ hai.

::: caution Sao lưu trước khi dọn lớn
Với site có nhiều ảnh và không bật thùng rác, hãy sao lưu trước. Xoá vĩnh viễn không có đường quay lại.
:::

## Bước tiếp theo

Để ngăn ảnh nặng tích tụ từ đầu, bật [Nén ảnh](thu-vien-hinh-anh-nen-anh). Quay lại [Thư viện ảnh](thu-vien-hinh-anh-anh) để xem lưới ảnh còn lại.
