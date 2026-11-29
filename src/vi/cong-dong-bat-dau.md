---
title: Bắt đầu với Blueky Community
nav_title: Bắt đầu
description: Kiểm điều kiện, mở trang Cộng đồng trong Blueky, bật khối đầu tiên ở Trải nghiệm rồi xem thử cổng bằng chế độ Xem như.
---

Làm theo các bước dưới đây để addon chạy trên cổng cộng đồng của bạn và bạn thấy kết quả ngay. Mất khoảng mười phút.

## Trước khi bắt đầu

::: note Điều kiện
FluentCommunity đã cài. Plugin Blueky đã có Mã bản quyền (License Key) hợp lệ: nhập ở Blueky → License Key, rồi cài addon ở Blueky → Kho addon. Thiếu key, addon báo cần License Key và không kích hoạt được.
:::

Một số phần cần thêm plugin: cấp độ cần FluentCommunity Pro (Bảng xếp hạng bật trong Cài đặt cổng); Mua ngay và gói thuê bao cần Blueky Lite. Danh sách đầy đủ ở [Tổng quan Cộng đồng](cong-dong-tong-quan).

## Các bước

::: steps
@step Mở menu Cộng đồng
Vào **Blueky › Cộng đồng**. Mục này có các trang **Trải nghiệm**, **Gamify**, **Hành trình**, **Thẻ thành viên**, **Shortcode** và **Cài đặt cổng**.

@step Điền tên, màu, trang chính
Mở **Trải nghiệm**, tab **Chung**, thẻ **Tên, màu, trang chính**. Điền **Tên cộng đồng**, **Màu nhấn**, **Trang giới thiệu**, **Trang trợ giúp**, **Trang đăng ký**. Ô nào để trống thì addon dùng giá trị mặc định (tên theo Cài đặt cổng, màu theo màu link của cổng).

@step Bật vài khối
Ở mỗi tab, bật công tắc của khối bạn cần. Bấm **Tuỳ chỉnh** dưới công tắc để bật từng khối con và điền chữ, đường dẫn của khối đó. Bấm **Lưu**.

@step Xem thử cổng
Mở cộng đồng, bấm logo Blueky ở chân sidebar (chỉ quản trị viên thấy), chọn **Thành viên** hoặc **Người lạ**. Thanh **Đang xem như** hiện ở đáy màn hình. Chi tiết ở [Xem như](cong-dong-xem-nhu).
:::

## Link quảng cáo vẫn mở đúng cổng

Khi cổng gắn ở gốc site (slug cổng để trống), FluentCommunity thường bỏ qua URL gốc có tham số lạ như `?utm_source=`, `?fbclid=` hay `?ref=`. Addon khai báo các tham số theo dõi phổ biến và mọi tham số WordPress không dùng là hợp lệ, nên link từ quảng cáo, email, giới thiệu vẫn mở cổng. Tham số vẫn nằm trong URL để Google Analytics, Pixel, FluentCRM đọc nguồn truy cập. Địa chỉ có tham số WordPress thật (như `?s=` tìm kiếm) vẫn do WordPress xử lý như cũ.

## Addon làm sẵn, không cần bật

- **Logo Blueky ở chân sidebar** thay nút WordPress (chỉ quản trị viên thấy); bấm vào mở menu Xem như và lối **Về quản trị**.
- **Font Blueky Inter** cho cổng và trang đăng nhập, đăng ký của cổng, tự host nên không cần thêm font ở theme.
- **Sản phẩm nổi bật của Hồ sơ thương hiệu** có thêm khoá học và cộng đồng (space) đã đăng, trừ space bí mật (cần Blueky 0.2.53 trở lên).

## Bước tiếp theo

Chọn khối giao diện ở [Trải nghiệm](cong-dong-trai-nghiem), hoặc đặt luật cấp ở [Gamify và cấp độ](cong-dong-cap-do).
