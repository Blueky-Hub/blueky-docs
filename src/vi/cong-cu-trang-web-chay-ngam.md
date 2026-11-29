---
title: Việc Blueky tự làm ngầm cho site chạy nhanh
nav_title: Tác vụ chạy ngầm
description: Blueky tự xoá bộ nhớ đệm trang khi giao diện đổi, gọn danh sách bài, nạp nhanh màn Blueky và tự chuyển addon sang tên thư mục mới.
---

Bốn việc dưới đây Blueky tự làm, không có màn hình cài đặt. Bạn đọc để biết khi nào chúng xảy ra và cách chỉnh nếu cần.

## Tự xoá bộ nhớ đệm trang

Plugin cache tự xoá bài khi bạn lưu bài, nhưng không biết khi Blueky đổi header, footer, màu, font hay menu, nên khách có thể thấy giao diện cũ đến khi bộ nhớ đệm hết hạn (LiteSpeed mặc định 7 ngày). Vì vậy Blueky tự xoá toàn bộ bộ nhớ đệm trang khi phần dùng chung của mọi trang đổi:

- tuỳ chỉnh giao diện (theme), CSS bổ sung, menu, widget;
- tên site, mô tả, biểu tượng site;
- các thay đổi Blueky ghi qua màn quản trị hoặc kết nối AI (MCP), và khi addon báo đổi thứ hiện trên mọi trang.

Hỗ trợ LiteSpeed Cache, WP Rocket, W3 Total Cache, WP Super Cache và WP Fastest Cache. Nhiều thay đổi trong một lượt chỉ xoá một lần ở cuối. Việc này chỉ chạy khi người có quyền sửa giao diện làm thay đổi (hoặc lệnh WP-Cron, WP-CLI); plugin tự ghi tuỳ chọn ở trang ngoài site không làm xoá cache liên tục.

## Danh sách gọn cho Phễu nội dung và Docs

Danh sách bài của **Phễu nội dung** và của **Docs** mặc định chỉ hiện Tiêu đề, **Trạng thái**, phân loại (như Phễu, Bộ tài liệu), Tác giả và Thời gian. Cột do plugin khác thêm (ví dụ SEO) được ẩn sẵn chứ không bị xoá; bật lại trong **Tuỳ chọn màn hình** ở góc trên. Người đã tự chọn cột thì Blueky giữ nguyên. Trạng thái hiện thành nhãn (Bản nháp, Đã xuất bản, Chờ duyệt…) thay cho chữ "— Bản nháp" dính sau tiêu đề. Lọc, tìm kiếm và thao tác hàng loạt vẫn của WordPress.

## Làn nhanh cho màn Blueky và API cộng đồng

Blueky tự cài một tệp nhỏ vào `mu-plugins` ("làn nhanh") để vài việc không phải nạp mọi plugin:

- **Chuyển màn trong Blueky không tải lại trang**: chỉ nạp Blueky, addon, plugin chúng cần và plugin bảo mật hoặc đăng nhập.
- **API của cộng đồng** (FluentCommunity và Blueky Community): bỏ qua vài plugin nặng không tham gia ở đó (kết nối MCP, Site Kit, SEOPress, Blocksy Companion).

Mọi yêu cầu khác nạp đủ plugin như thường, và quyền vẫn do WordPress kiểm tra. Người quản lý hosting chỉnh bằng hằng trong `wp-config.php`: `BLUEKY_FAST_LANE_KEEP` (giữ thêm plugin), `BLUEKY_FAST_LANE_SKIP` (bỏ thêm ở làn cộng đồng), `BLUEKY_FAST_LANE_COMMUNITY` đặt `false` (tắt làn cộng đồng), `BLUEKY_FAST_LANE` đặt `false` (tắt cả hai). Màn **Blueky Labs** không đi làn nhanh.

## Tự chuyển addon sang tên thư mục mới

Một số addon từng đổi tên thư mục (ví dụ Gateway thành Lite, tour booking thành Booking, bluekykit-docs thành Docs). Khi một quản trị viên có quyền cài plugin mở màn quản trị, Blueky tự tải bản mới (kèm License Key), cài, kích hoạt, rồi gỡ thư mục cũ. Tour, đơn, đặt bàn, tài liệu và cài đặt giữ nguyên. Xong bạn thấy thông báo "Blueky Master đã chuyển về thư mục quen thuộc (blueky). Mã bản quyền, addon, nội dung và cài đặt giữ nguyên." nếu là plugin chính. Nếu lỗi, Blueky thử lại sau 6 giờ.

## Tiếp theo

Các việc bảo vệ nằm ở [Bảo vệ superadmin và plugin Blueky](cong-cu-trang-web-bao-ve-superadmin). Muốn gọn khu quản trị, xem [Mặc định an toàn và quản trị gọn](cong-cu-trang-web-an-toan-quan-tri).
