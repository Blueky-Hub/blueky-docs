---
title: Link xem trước bản nháp và tự đăng bài lỡ lịch
nav_title: Link xem trước bản nháp
description: Gửi link xem trước cho người chưa đăng nhập duyệt bản nháp, đặt số ngày hết hạn, và để Blueky tự đăng các bài hẹn giờ mà WP-Cron bỏ lỡ.
---

Khung **Xuất bản** của [Dọn WordPress](cong-cu-trang-web-don-wordpress-tong-quan) có hai công tắc: **Link xem trước bản nháp** cho khách xem trang chưa đăng mà không cần tài khoản, và **Tự đăng bài lỡ lịch** để bài hẹn giờ không bị kẹt khi WP-Cron chạy sót.

## Link xem trước bản nháp

Link xem trước là một đường dẫn có khoá ngẫu nhiên. Ai có link đều xem được trang hoặc bài ở trạng thái nháp, chờ duyệt hoặc hẹn giờ mà không phải đăng nhập, rất tiện để gửi khách duyệt hoặc thử trên điện thoại. Công tắc này **bật sẵn**.

::: steps
@step Đặt số ngày còn hạn
Ở khung **Xuất bản**, nhập **Số ngày link còn hạn** (từ 1 đến 365, mặc định 30) cạnh công tắc rồi bấm **Lưu**.

@step Chép link
Ở cây Trang hoặc Bài viết của Blueky, bấm nút **Sao chép link xem trước công khai** của bài chưa đăng. Link được tạo ở lần đầu bấm, rồi hiện thông báo **Đã sao chép link xem trước công khai**. Nếu trình duyệt chặn bộ nhớ tạm, một hộp hiện ra để bạn chép tay.

@step Gửi cho khách
Người nhận mở link là thấy trang như đã xuất bản, không cần đăng nhập.

@step Tắt khi không cần
Mỗi bài tắt được link riêng ở Quy trình xuất bản bằng nút **Tắt link**; link cũ chết ngay.
:::

Những điều cần biết:

- Link chỉ dùng được cho bài **nháp, chờ duyệt hoặc hẹn giờ** của loại nội dung xem được trên trang. Bài riêng tư không bao giờ mở công khai.
- Hết số ngày đã đặt, người mở link thấy "Link xem trước đã hết hạn. Nhờ chủ site gửi link mới." Bạn chép lại là có link mới.
- Khi bài được xuất bản, chuyển riêng tư hoặc bỏ vào thùng rác, link cũ hết tác dụng.
- Trang xem trước không cho lập chỉ mục, không lưu bộ nhớ đệm, không nhận bình luận và không lộ khoá khi khách bấm liên kết ra ngoài.

## Tự đăng bài lỡ lịch

Đôi khi WP-Cron bỏ lỡ và bài hẹn giờ vẫn ở trạng thái hẹn dù đã quá giờ. Bật **Tự đăng bài lỡ lịch** thì cứ 15 phút Blueky kiểm tra một lần và đăng các bài đã quá giờ (tối đa 20 bài mỗi lượt). Việc này chạy khi có người vào site, giống cách WP-Cron làm.

## Tiếp theo

Cần bản nháp để thử? [Nhân bản trang, bài](cong-cu-trang-web-cong-cu-noi-dung) tạo nhanh một bản. Muốn kiểm tra khách thấy gì sau khi đăng, dùng [Xem như](cong-cu-trang-web-xem-nhu).
