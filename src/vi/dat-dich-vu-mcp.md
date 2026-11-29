---
title: Ability MCP của Blueky Booking cho trợ lý AI
nav_title: Ability MCP
description: Các ability MCP để trợ lý AI xem và đổi loại đặt chỗ, duyệt đơn đặt bàn, xem đơn gọi món, lập hoặc sửa báo giá và tính giá tour, kèm quyền cần có.
---

Blueky Booking đăng ký các ability trong kết nối AI (MCP) để một trợ lý AI làm thay một số việc bạn làm trên màn quản trị. Mô tả của các ability viết bằng tiếng Anh vì trợ lý đọc chúng, không phải người dùng cuối. Cách bật và kết nối MCP nằm ở phần kết nối AI của Blueky.

## Danh sách ability

| Ability | Làm gì | Quyền cần |
|---|---|---|
| `blueky-booking/get-booking-types` | Liệt kê các loại đặt chỗ (tour, restaurant, consult), loại nào đang bật và loại bài mỗi loại dùng | Sửa bài |
| `blueky-booking/update-booking-types` | Đặt danh sách loại đang bật (bật cùng lúc nhiều loại được). Tắt chỉ ẩn, bài và đơn giữ nguyên | Quản trị |
| `blueky-booking/list-reservations` | Liệt kê đơn đặt bàn, lịch hẹn (và đơn tour trực tiếp) theo ngày giờ. Mặc định đơn sắp tới chờ và đã xác nhận. Lọc theo loại, trạng thái, bài, từ và đến ngày | Quyền xem đơn đặt chỗ |
| `blueky-booking/update-reservation` | Đổi trạng thái một đơn (chờ, đã xác nhận, hoàn tất, huỷ, không đến). Xác nhận hoặc huỷ gửi email cho khách, trừ khi tắt `notify` | Quyền xem đơn đặt chỗ |
| `blueky-booking/list-food-orders` | Liệt kê đơn gọi món, mới nhất trước: số đơn, giờ, hình thức, bàn, nhà hàng, món, khách, tổng, trạng thái. Mặc định hôm nay; chỉ có khi site có WooCommerce | Quyền xem đơn WooCommerce |
| `blueky-tour/list-quotes` | Liệt kê báo giá, hoá đơn: số, trạng thái, khách, tổng, đã thu, còn lại, link khách. Lọc theo loại, trạng thái, từ khoá | Quyền xem đơn WooCommerce |
| `blueky-tour/get-quote` | Đọc một phiếu theo ID hoặc số phiếu, kèm tổng tiền do máy chủ tính | Như trên |
| `blueky-tour/save-quote` | Tạo hoặc sửa phiếu: khách, tour, dòng hàng, phí, giảm giá, thuế, cách thanh toán, hạn, ghi chú, ngôn ngữ | Như trên |
| `blueky-tour/convert-quote-to-invoice` | Tạo hoá đơn nháp từ báo giá; chạy lại trả cùng hoá đơn | Như trên |
| `blueky-tour/price-tour` | Tính giá tour theo bảng giá cho số người lớn và trẻ em, trả sẵn các dòng cho báo giá; không lưu gì. Bỏ `tour_id` thì liệt kê các tour | Như trên |

Trạng thái cho `update-reservation` là `pending`, `confirmed`, `done`, `cancelled`, `no_show`. Hoá đơn và báo giá dùng trạng thái `draft`, `sent`, `accepted`, `partial`, `paid`, `cancelled`.

## Việc AI phải hỏi lại bạn

Ability đổi dữ liệu gắn cờ "phá huỷ" để trợ lý hỏi bạn trước khi chạy. Với Blueky Booking, đó là `update-reservation` (vì huỷ đơn gửi email cho khách) và `save-quote` (vì có thể ghi trạng thái đã trả hoặc huỷ, hay thay cả danh sách dòng). Các ability chỉ đọc không cần hỏi.

## Mẹo dùng

- Bảng giá tour có sẵn thì dùng `price-tour` rồi mới `save-quote`: giá khớp với form đặt tour.
- Muốn thay đổi loại đặt chỗ thì gọi `get-booking-types` trước để biết loại nào đang bật.
- Các ô cấu hình của nhà hàng và dịch vụ tư vấn nằm trong post meta `bkb_*` (giờ mở cửa, ngày, bước giờ, thời lượng, sức chứa, đặt trước tối thiểu, nhận đặt xa nhất…), đọc và ghi được bằng ability nội dung của Blueky.

Xem các màn tương ứng ở [Đơn đặt bàn và lịch hẹn](dat-dich-vu-don-ban-lich), [Đơn gọi món](dat-dich-vu-don-goi-mon) và [Báo giá và hoá đơn: danh sách](dat-dich-vu-bao-gia-danh-sach).
