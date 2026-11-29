---
title: Quản lý khoản thanh toán
nav_title: Quản lý thanh toán
description: Xem, lọc và xử lý từng khoản thanh toán: sao chép link, gửi lại email, đánh dấu đã thanh toán, huỷ, mở lại, chạy lại việc sau thanh toán.
---

Tab **Khoản thanh toán** (Blueky → Bán hàng → Thanh toán) liệt kê mọi yêu cầu thanh toán, mới nhất trước, 20 khoản mỗi trang. Từ đây bạn mở từng khoản để xem tiền đã về chưa và xử lý khi cần.

## Cách dùng

::: steps
@step Tìm khoản thanh toán
Chọn trạng thái hoặc gõ nội dung vào ô **Tìm nội dung**, rồi bấm **Lọc**. Bấm **Xoá bộ lọc** để quay lại danh sách đầy đủ.

@step Mở chi tiết
Bấm vào mã để xem số tiền, khách hàng và **Lịch sử** của khoản.

@step Gửi lại link
Khách chưa trả? Bấm **Sao chép link** rồi nhắn cho khách, hoặc bấm **Gửi lại link qua email** (chỉ hiện khi khoản có email hợp lệ).

@step Khách trả cách khác
Nhận tiền mặt hoặc chuyển khoản ngoài SePay? Bấm **Đánh dấu đã thanh toán**. Hộp xác nhận hỏi lại vì không có giao dịch SePay đi kèm.

@step Huỷ hoặc mở lại
Bấm **Huỷ** với khoản không dùng nữa. Khoản đã huỷ vẫn **Mở lại** được.
:::

::: tip
Khoản trả qua SePay tự chuyển sang **Đã thanh toán**, bạn không cần làm gì.
:::

## Các cột trong danh sách

| Cột | Nội dung |
|---|---|
| **Mã** | Mã khoản (tiền tố + số), bấm để mở chi tiết. Khoản chưa trả có sẵn nút **Đánh dấu đã thanh toán** |
| **Nội dung** | Khoản thu là gì, kèm nguồn nếu khoản do chỗ khác tạo (sản phẩm, thuê bao, addon khác) |
| **Khách hàng** | Tên và email |
| **Số tiền** | Tổng tiền; khoản trả thiếu có thêm dòng "đã nhận …" |
| **Trạng thái** | Xem bảng dưới |
| **Ngày tạo** | Ngày giờ tạo |

## Trạng thái của khoản

| Trạng thái | Nghĩa |
|---|---|
| **Chờ thanh toán** | Chưa nhận đồng nào |
| **Trả thiếu** | Đã nhận một phần, còn thiếu |
| **Đã thanh toán** | Đủ tiền |
| **Đã huỷ** | Có thể mở lại |
| **Thử** | Khoản tạo khi bật chế độ thử, không có tiền thật |
| **Chưa xử lý xong** | Tiền đã về nhưng việc sau thanh toán (xác nhận đặt chỗ, gia hạn thuê bao, email biên nhận) chưa chạy xong |

## Chi tiết một khoản

Trang chi tiết có số tiền (kèm số đã nhận và còn thiếu), **Link thanh toán** với nút **Sao chép link** và **Mở trang thanh toán**, thông tin khách, **Ghi chú cho khách**, **Tạo từ**, ngày tạo và ngày thanh toán. Các nút thay đổi theo trạng thái:

- **Chờ thanh toán** hoặc **Trả thiếu**: **Đánh dấu đã thanh toán**, **Gửi lại link qua email**, **Huỷ**.
- **Đã huỷ**: **Mở lại**.
- **Chưa xử lý xong**: **Chạy lại việc sau thanh toán**. Hệ thống tự thử lại vài lần; xem lỗi ở **Lịch sử** rồi bấm nút này để chạy lại.
- Mọi khoản chưa thanh toán: **Chuyển vào thùng rác**. Khoản đã thanh toán không chuyển vào thùng rác được.

::: caution Khoản đã huỷ
Không đánh dấu đã thanh toán trực tiếp cho khoản đã huỷ: hãy **Mở lại** trước. Nếu tiền về cho khoản đã huỷ, site ghi vào **Lịch sử**, báo cho người nhận ở **Báo khi tiền về** và bạn kiểm tra rồi hoàn tiền tay nếu cần.
:::

## Trên Tổng quan Blueky

Thẻ Thanh toán ở Tổng quan Blueky cho biết SePay đã sẵn sàng chưa (**Chưa cài đặt** nếu chưa), có đang ở **Chế độ thử** không, có bao nhiêu khoản đang chờ thanh toán, và có nút **Tạo yêu cầu thanh toán**.

## Bước tiếp theo

Chưa có khoản nào? [Tạo yêu cầu thanh toán](ban-hang-tao-yeu-cau). Tiền về nhưng khoản chưa chuyển trạng thái? Xem [Xem giao dịch chuyển khoản](ban-hang-giao-dich). Muốn biết khách thấy gì khi nhận link, đọc [Khách nhận gì](ban-hang-khach-nhan-gi).
