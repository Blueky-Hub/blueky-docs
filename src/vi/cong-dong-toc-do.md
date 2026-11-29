---
title: Tốc độ và sửa lỗi cho cổng cộng đồng
nav_title: Tốc độ và sửa lỗi
description: Bốn khối giúp cổng tải nhẹ hơn và sửa lỗi khi cộng đồng nằm trong thư mục con, gồm trình phát video, nạp khối, bản dịch, đường Tin nhắn.
---

Cụm **Tốc độ & sửa lỗi** ở tab **Chung** của **Trải nghiệm** gồm bốn khối. Chúng không đổi giao diện mà làm trang nhẹ hơn hoặc sửa lỗi đường dẫn. Bật cả cụm rồi bấm **Tuỳ chỉnh** nếu chỉ cần một vài khối.

## Các khối

| Khối | Làm gì |
|:---|:---|
| Sửa đường Tin nhắn, thông báo đẩy | Khi cộng đồng nằm trong thư mục con: Tin nhắn tức thì hết lỗi 403, thông báo đẩy tìm đúng tệp nhận thông báo |
| Nạp trình phát video khi cần | Trình phát video (khoảng 1,2 MB) chỉ tải khi trang có video. Trang bài học và khoá học vẫn tải sẵn như cũ |
| Nạp khối theo trang | Hộp sự kiện, Trang Lịch gọn, Thanh soạn thảo, Bài học dễ đọc, Bảng xếp hạng dễ đọc chỉ tải khi trang cần (khoảng 125 KB) |
| Lưu bản dịch cổng thành tệp | Bản dịch của cổng (khoảng 190 KB) tải một lần rồi trình duyệt giữ lại, thay vì nằm trong mỗi trang |

## Cách dùng

::: steps
@step Mở cụm
Vào **Trải nghiệm**, tab **Chung**, cụm **Tốc độ & sửa lỗi**.

@step Bật công tắc
Bật công tắc chung để bật cả bốn khối, hoặc bấm **Tuỳ chỉnh** và chọn từng khối.

@step Lưu rồi tải lại cổng
Bấm **Lưu**, mở cổng và kiểm tra trang bài học, Lịch, Tin nhắn vẫn chạy bình thường.
:::

## Điều cần biết

- **Tệp tạo sẵn**: các khối bạn bật được gộp thành một tệp JavaScript và một tệp CSS trong thư mục `uploads/blueky-community`. Nếu site không ghi được vào uploads, addon nạp rời từng tệp, chậm hơn nhưng vẫn chạy.
- **Bản dịch cổng**: nếu tệp bản dịch không tải được, giao diện hiện tiếng Anh thay vì hỏng.
- **Font**: cổng dùng font Blueky Inter tự host (khoảng 58 KB thay vì 319 KB), không cần bật.

::: tip Tắt khi nghi ngờ
Có trang bài học hay Lịch chạy lạ sau khi bật, tắt **Nạp khối theo trang** trước tiên rồi tải lại cổng để so sánh.
:::

## Bước tiếp theo

Xem các khối giao diện khác ở [Trải nghiệm](cong-dong-trai-nghiem), hoặc kiểm tra cổng bằng [Xem như](cong-dong-xem-nhu).
