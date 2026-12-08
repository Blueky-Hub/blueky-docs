---
title: Email gửi dồn và việc hẹn giờ WP-Cron
nav_title: Email gửi dồn, WP-Cron
description: Một người nhận ba email cùng lúc, thư nhắc đến trễ hoặc dồn một lần. Vì sao WP-Cron làm việc tự động chạy dồn trên site ít khách và cách chuyển sang cron thật.
---

WordPress không có bộ hẹn giờ riêng: việc hẹn giờ (WP-Cron) chỉ chạy khi có người mở một trang của site. Site ít khách thì các việc đến hạn dồn lại, rồi chạy cùng lúc ở lượt truy cập kế tiếp. Với email, điều này gây ra hai kiểu lỗi: thư đến trễ và nhiều thư tới cùng một lúc.

## Việc nào của Blueky chạy bằng WP-Cron

| Addon | Việc hẹn giờ | Chu kỳ |
|---|---|---|
| Blueky Support | Tự hoàn thành phiếu khách im lặng quá số ngày đã đặt (xem [Quy tắc phiếu](ho-tro-khach-hang-quy-tac-phieu)) | Mỗi giờ |
| Blueky Lite | Kiểm tra hạn thuê bao, tạo khoản kỳ tới, gửi thư gia hạn (xem [Quản lý thuê bao](ban-hang-thue-bao)) | Mỗi 15 phút |

Nếu cron chạy trễ, các thư kèm theo (phiếu tự hoàn thành, nhắc gia hạn) cũng trễ theo.

## Chuyển sang cron thật

1. Trong `wp-config.php`, thêm dòng `define( 'DISABLE_WP_CRON', true );` để WordPress thôi chạy cron theo lượt khách.
2. Trên máy chủ hoặc hosting, tạo một cron job gọi `wp-cron.php` của site mỗi phút (hoặc mỗi 5 phút nếu hosting giới hạn).
3. Vài phút sau, kiểm tra các việc hẹn giờ đã chạy đúng giờ: thuê bao đến hạn được cập nhật, phiếu tự hoàn thành đúng hạn.

## Một người nhận ba email cùng lúc

Với email giỏ hàng bỏ dở của FunnelKit, hai nguyên nhân hay gặp:

- Các bước trong kịch bản có khoảng chờ bằng 0 hoặc quá ngắn: đặt khoảng chờ giữa các email (ví dụ 1 giờ, 1 ngày, 3 ngày).
- Nhiều kịch bản giỏ bỏ dở cùng bật, mỗi kịch bản gửi một thư: chỉ giữ **một** kịch bản.

Ngoài ra, cron chạy dồn như trên cũng làm các thư đến hạn trong nhiều giờ được gửi cùng một lượt.

## Bước tiếp theo

Thư tới địa chỉ lạ thì xem [Chặn email giỏ hàng bỏ dở do bot spam](email-chan-spam-gio-bo-do). Thư không tới hoặc vào thư rác thì xem [Email không tới khách hoặc vào thư rác](email-khong-toi-khach).
