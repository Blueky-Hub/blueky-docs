---
title: Chặn bot spam làm email giỏ hàng bỏ rơi gửi tràn lan
nav_title: Chặn bot spam giỏ hàng
description: Bot thêm hàng vào giỏ rồi Blueky Tự động hoá gửi email giỏ bỏ rơi tới địa chỉ rác. Cách chặn bot ở trang thanh toán và chỉnh kịch bản.
---

Nhật ký thư đầy email "giỏ hàng bỏ rơi" gửi tới những địa chỉ bạn không biết, và phần lớn bị chặn (suppressed): đó là dấu hiệu bot đang thêm hàng vào giỏ và điền email rác ở trang thanh toán. Loại thư này do kịch bản giỏ hàng bỏ rơi của Blueky Tự động hoá gửi, nên cách chặn nằm ở trang thanh toán và ở các kịch bản đó.

## Dấu hiệu bạn đang bị spam

- Nhiều email giống hệt nhau (cùng tiêu đề) gửi tới nhiều địa chỉ khác nhau trong cùng một ngày.
- Địa chỉ nhận trông ngẫu nhiên, hoặc thuộc những tên miền bạn chưa từng có khách.
- Trong nhật ký của nhà cung cấp gửi thư, phần lớn thư có trạng thái bị chặn (suppressed): địa chỉ đó từng dội thư hoặc báo spam. Nhà cung cấp không gửi nữa, nhưng mỗi lần thử vẫn có thể tính vào hạn mức thư của bạn.
- Số giỏ bỏ rơi trong Blueky Tự động hoá tăng vọt, nhưng doanh thu và số đơn thật không đổi.
- Một người nhận liền ba email cùng lúc (xem mục cuối trang).

## Vì sao bot làm được điều này

Blueky Tự động hoá thường ghi lại giỏ ngay khi có người điền email ở trang thanh toán. Nếu sau một khoảng chờ mà giỏ không thành đơn, giỏ đó được coi là bỏ rơi và kịch bản gửi thư chạy. Bot không cần mua hàng: thêm một sản phẩm vào giỏ và điền một địa chỉ bất kỳ là đủ để kịch bản chạy cho địa chỉ đó. Vì địa chỉ là rác nên thư dội lại, và tên miền gửi thư của bạn mất điểm uy tín dần.

## Bước 1: chặn bot ở trang thanh toán

Đây là lớp hiệu quả nhất, vì bot không điền được email thì Blueky Tự động hoá không có gì để ghi.

1. **Xác minh người thật.** Thêm Cloudflare Turnstile (hoặc một công cụ tương đương) vào form thanh toán, bằng plugin hỗ trợ WooCommerce hoặc theo hướng dẫn của dịch vụ đó.
2. **Ô bẫy ẩn.** Thêm một ô người thật không thấy; bot điền vào ô đó thì bị từ chối.
3. **Giới hạn tốc độ theo IP.** Ở Cloudflare (hoặc máy chủ), đặt luật giới hạn số lần một IP được gọi đường dẫn thêm vào giỏ (`?add-to-cart=`) và trang thanh toán trong một khoảng ngắn. Chọn ngưỡng đủ cao để khách thật không bị chặn, rồi hạ dần khi thấy bot vẫn lọt.
4. **Chặn nguồn spam.** Nếu thấy hầu hết lượt spam đến từ vài IP, quốc gia hoặc mạng nhất định mà bạn không có khách, hãy chặn hoặc thách thức riêng các nguồn đó.

::: caution Đừng chặn nhầm thanh toán thật
Không đặt thách thức hay giới hạn lên trang trả về của cổng thanh toán và các địa chỉ webhook, vì chúng do máy chủ gọi chứ không phải người dùng. Sau khi bật, tự đặt thử một đơn để kiểm tra.
:::

Giới hạn sẵn có của Blueky Booking chỉ áp dụng cho form của nó (đặt bàn, lịch tư vấn, báo giá), không áp dụng cho giỏ hàng WooCommerce. Bảng giới hạn ở [Tổng quan Gửi email](email-tong-quan).

## Bước 2: chỉnh Blueky Tự động hoá để bot không kích hoạt thư

Tên nhãn có thể khác đôi chút theo phiên bản; hãy tìm mục có ý nghĩa tương ứng.

| Việc cần làm | Tác dụng |
|---|---|
| Tăng thời gian chờ trước khi coi giỏ là bỏ rơi (ví dụ 60 phút) | Giỏ vừa tạo chưa kích hoạt thư ngay, giảm lượt gửi cho giỏ bot bỏ đi nhanh |
| Bật tuỳ chọn cần khách đồng ý trước khi theo dõi giỏ | Bot thường không tích đồng ý nên không bị ghi |
| Thêm điều kiện cho kịch bản (giá trị giỏ tối thiểu, loại trừ tên miền email tạm thời) | Giỏ rác không vào kịch bản |
| Cho mỗi liên hệ vào kịch bản một lần trong một khoảng thời gian | Một địa chỉ không nhận cả chuỗi thư lặp lại |

## Bước 3: dọn sau khi bị spam

1. Trong Blueky Tự động hoá, xoá hoặc huỷ các giỏ bỏ rơi và liên hệ có email lạ, để kịch bản không gửi tiếp những thư còn xếp hàng.
2. Giữ nguyên danh sách địa chỉ bị chặn của nhà cung cấp gửi thư. Đừng gỡ để gửi lại: các địa chỉ đó đã dội thư.
3. Nếu uy tín tên miền đã xuống (thư thật vào thư rác), xem [Email không tới khách hoặc vào thư rác](email-khong-toi-khach).

## Một người nhận ba email cùng lúc

- Đặt khoảng chờ giữa các email trong kịch bản (ví dụ 1 giờ, 1 ngày, 3 ngày). Khoảng chờ bằng 0 làm cả chuỗi thư gửi dồn.
- Kiểm tra chỉ có **một** kịch bản giỏ bỏ rơi đang bật. Ba tiêu đề khác nhau cùng tới một người thường là ba kịch bản riêng.

## Kiểm tra bạn đã chặn được chưa

Theo dõi nhật ký thư trong vài ngày. Số email lạ giảm rõ, số thư bị chặn giảm theo, và giỏ bỏ rơi trong Blueky Tự động hoá về mức gần với số đơn thật là dấu hiệu lớp chặn đang hoạt động. Nếu vẫn còn, hạ ngưỡng giới hạn tốc độ ở bước 1.

## Bước tiếp theo

Xem các nguồn email khác ở [Tổng quan Gửi email](email-tong-quan). Sự kiện và merge tag của Blueky cho email tự động ở [Dùng AI và email tự động với Bán hàng](ban-hang-ai-funnelkit).
