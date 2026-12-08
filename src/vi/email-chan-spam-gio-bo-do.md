---
title: Chặn email giỏ hàng bỏ dở do bot spam
nav_title: Chặn spam giỏ bỏ dở
description: Bot thêm hàng vào giỏ rồi FunnelKit gửi email giỏ bỏ dở tới địa chỉ rác. Cách chặn bot ở trang thanh toán và chỉnh FunnelKit để không gửi dồn.
---

Nhật ký thư đầy email "giỏ hàng bỏ dở" gửi tới địa chỉ lạ, phần lớn bị chặn (suppressed), nghĩa là bot đang thêm hàng vào giỏ và điền email rác ở trang thanh toán. Blueky không gửi loại thư này: FunnelKit Automations gửi, nên cách chặn nằm ở trang thanh toán và ở FunnelKit.

## Chặn bot ở trang thanh toán

FunnelKit ghi giỏ ngay khi có người điền email, nên chặn bot ở đây là hiệu quả nhất.

1. Thêm xác minh người thật (ví dụ Cloudflare Turnstile) hoặc ô bẫy ẩn vào form thanh toán.
2. Đặt giới hạn tốc độ theo IP cho đường dẫn thêm vào giỏ (`?add-to-cart=`) và trang thanh toán, ở Cloudflare hoặc máy chủ.

Giới hạn sẵn có của Blueky Booking chỉ áp dụng cho form của nó, không áp dụng cho giỏ hàng WooCommerce.

## Chỉnh FunnelKit

Tên nhãn có thể khác theo phiên bản FunnelKit; hãy tìm mục tương ứng.

- Tăng thời gian chờ trước khi coi giỏ là bỏ dở (ví dụ 60 phút).
- Bật tuỳ chọn cần khách đồng ý trước khi theo dõi giỏ.
- Thêm điều kiện cho kịch bản, ví dụ giá trị giỏ tối thiểu.
- Cho mỗi liên hệ vào kịch bản một lần trong một khoảng thời gian.

## Một người nhận ba email cùng lúc

- Đặt khoảng chờ giữa các email trong kịch bản (ví dụ 1 giờ, 1 ngày, 3 ngày); khoảng chờ bằng 0 làm thư gửi dồn.
- Kiểm tra chỉ có **một** kịch bản giỏ bỏ dở đang bật.
- Site ít khách thì việc hẹn giờ chạy dồn: xem [Email gửi dồn và việc hẹn giờ WP-Cron](email-gui-don-wp-cron).

## Bước tiếp theo

Xem nguồn email khác ở [Tổng quan Email](email-tong-quan). Sự kiện và merge tag FunnelKit của Blueky ở [Dùng AI và FunnelKit với Bán hàng](ban-hang-ai-funnelkit).
