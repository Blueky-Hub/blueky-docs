---
title: Dọn ảnh không dùng khỏi Thư viện
nav_title: Dọn ảnh không dùng
description: Quét ảnh không còn nơi nào dùng, xem lý do và dung lượng sẽ giải phóng, chọn ảnh muốn dọn rồi chuyển vào thùng rác 30 ngày và khôi phục khi cần.
---

Chức năng **Dọn ảnh không dùng** tìm những ảnh nằm trong Thư viện nhưng không còn trang, bài hay cài đặt nào dùng, để bạn xoá bớt và giảm dung lượng. Nút này chỉ hiện với quản trị viên, trên thanh công cụ của tab **Ảnh**.

## Cách dùng

::: steps
@step Quét thử
Bấm **Dọn ảnh không dùng**. Hộp thoại báo **Đang kiểm mọi bài, trang, sản phẩm, cài đặt và giao diện…**. Lần quét này không xoá gì. Ảnh tải lên trong 7 ngày gần đây được bỏ qua vì thường đang soạn bài.

@step Xem kết quả
Hộp thoại ghi số ảnh không được dùng ở đâu cùng dung lượng, kèm lưới ảnh. Nếu không có ảnh thừa, bạn thấy **Ảnh nào cũng đang được dùng. Không có gì để dọn.** Mỗi ảnh có nút **Vì sao cho là không dùng?** giải thích Blueky đã tìm ở đâu mà không thấy.

@step Chọn ảnh muốn dọn
Mặc định chưa chọn ảnh nào (**Chưa chọn ảnh nào. Bấm vào ảnh muốn dọn.**). Bấm vào ảnh để chọn, hoặc dùng **Chọn hết** và **Bỏ chọn hết**. **Chọn hết** hỏi xác nhận vì có thể gồm cả ảnh chưa hiện trong lưới; phần chưa hiện được tính vào ("+n ảnh nữa"). Các bản ngôn ngữ dùng chung một tệp được tính một ảnh: không bản nào đang dùng thì dọn cùng nhau, một bản đang dùng thì giữ cả nhóm.

@step Chuyển vào thùng rác
Bấm **Chuyển n ảnh vào thùng rác**, đọc hộp xác nhận rồi đồng ý. Ảnh được chuyển theo từng lô, kèm tiến trình **Đang chuyển vào thùng rác a/b…**. Ảnh vừa được dùng sau lần quét sẽ được giữ lại và Blueky báo số ảnh giữ lại.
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

## Thùng rác và khôi phục

- Dọn ảnh **luôn chuyển vào thùng rác**, kể cả khi site chưa bật thùng rác cho thư viện. Tệp vẫn nằm nguyên trên máy chủ.
- Ảnh giữ trong thùng rác số ngày của WordPress (hằng `EMPTY_TRASH_DAYS`, mặc định 30 ngày). Hết số ngày, ảnh bị xoá hẳn.
- Mở tab **Thùng rác** trong hộp Dọn ảnh để xem ảnh đã dọn kèm số ngày còn lại ("còn n ngày"). Chọn ảnh rồi bấm **Khôi phục n ảnh** để đưa về Thư viện. **Về ảnh không dùng** quay lại danh sách quét.
- Site đặt `EMPTY_TRASH_DAYS` bằng 0 (tắt thùng rác) thì Blueky không dọn và báo chưa xoá ảnh nào, để tránh xoá vĩnh viễn.
- Danh sách quét chỉ có hiệu lực 30 phút. Quá hạn, bạn nhận thông báo "Kết quả quét đã hết hạn. Quét lại."
- Blueky chỉ dọn ảnh nằm trong danh sách vừa quét mà bạn đã xem; một ảnh đã dọn không thể gửi lại lần thứ hai.

::: caution Vẫn nên sao lưu trước khi dọn lớn
Ảnh trong thùng rác khôi phục được, nhưng hết số ngày là mất hẳn. Với site có nhiều ảnh, hãy sao lưu trước.
:::

## Bước tiếp theo

Để ngăn ảnh nặng tích tụ từ đầu, bật [Nén ảnh](thu-vien-hinh-anh-nen-anh). Quay lại [Thư viện ảnh](thu-vien-hinh-anh-anh) để xem lưới ảnh còn lại.
