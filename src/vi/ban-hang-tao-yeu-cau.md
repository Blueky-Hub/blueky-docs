---
title: Tạo yêu cầu thanh toán
nav_title: Tạo yêu cầu thanh toán
description: Nhập số tiền, nội dung và thông tin khách rồi tạo yêu cầu thanh toán một lần hoặc định kỳ, gửi link cho khách qua email hoặc tin nhắn.
---

Tab **Tạo yêu cầu** (Blueky → Bán hàng → Thanh toán) tạo một khoản thu cho một khách: một lần, hoặc định kỳ (thuê bao). Tạo xong bạn nhận link thanh toán để gửi cho khách.

## Cách dùng

::: steps
@step Số tiền và nội dung
Nhập **Số tiền (VND)** và **Nội dung** khoản thu, ví dụ "Đặt cọc tour 2 ngày".

@step Thông tin khách hàng
**Tên khách hàng**, **Email** và **Điện thoại** giúp bạn biết ai đã trả.

@step Thêm ghi chú
Không bắt buộc: **Ghi chú cho khách** là lời nhắn ngắn hiện trên trang thanh toán.

@step Trang sau khi trả
Không bắt buộc: ô **Sau khi trả xong, mở** là địa chỉ trang mà nút **Tiếp tục** trên trang đã thanh toán dẫn tới.

@step Tạo và gửi
Đánh dấu ô gửi email nếu muốn, rồi bấm **Tạo yêu cầu thanh toán**.
:::

::: tip
Khách không có email? Mở khoản vừa tạo, bấm **Sao chép link** và nhắn cho khách.
:::

## Các ô trong form

| Ô | Việc làm |
|---|---|
| **Kiểu thu** | **Một lần** hoặc **Định kỳ**. Chỉ hiện khi bật **Thu định kỳ** ở [Cài đặt Bán hàng](ban-hang-cai-dat) |
| **Lấy theo sản phẩm** | Kiểu Một lần: chọn sản phẩm để điền sẵn nội dung và số tiền. **— Tự nhập —** để tự gõ |
| **Lấy theo gói** | Kiểu Định kỳ: chọn gói để điền sẵn giá và chu kỳ |
| **Số tiền (VND)** | Chỉ nhập chữ số, ví dụ 500000 |
| **Nội dung** | Bắt buộc, khách thấy ở trang thanh toán |
| **Giá mỗi kỳ (VND)**, **Chu kỳ**, **Số kỳ**, **Phí một lần** | Chỉ ở kiểu Định kỳ. Chu kỳ tính theo Ngày, Tuần, Tháng hoặc Năm. **Số kỳ** 0 là đến khi huỷ. **Phí một lần** chỉ cộng vào kỳ đầu |
| **Bắt đầu** | Kiểu Định kỳ: kỳ đầu tính từ ngày này, hoặc từ ngày trả nếu trả sau |
| **Tên khách hàng**, **Email**, **Điện thoại** | Thông tin khách |
| **Ghi chú cho khách** | Lời nhắn kèm theo |
| **Sau khi trả xong, mở** | Địa chỉ cho nút **Tiếp tục** |
| **Gửi link thanh toán cho khách qua email** | Mặc định theo ô **Email cho khách** trong Cài đặt |

Nút tạo là **Tạo yêu cầu thanh toán** (kiểu Một lần) hoặc **Tạo thuê bao** (kiểu Định kỳ).

## Giới hạn

- Số tiền phải lớn hơn 0 và không quá 10.000.000.000 đồng (chặn số nhập nhầm).
- Thiếu số tiền hoặc nội dung thì site báo "Nhập số tiền (VND) lớn hơn 0." hoặc "Nhập nội dung khoản thanh toán." và không tạo.
- Email chỉ được gửi khi bạn nhập email hợp lệ.
- Khoản tạo khi bật **Chế độ thử** được đánh dấu **Thử** và không thu tiền thật.

## Sau khi tạo

Site báo "Đã tạo yêu cầu thanh toán. Gửi link cho khách." và mở trang chi tiết khoản; kiểu Định kỳ thì mở trang chi tiết thuê bao ("Đã tạo thuê bao. Khách nhận link trả kỳ đầu.").

## Bước tiếp theo

Theo dõi khoản ở [Quản lý khoản thanh toán](ban-hang-thanh-toan). Muốn bán lặp lại cùng một thứ, khai báo nó ở [Sản phẩm và mã nhúng](ban-hang-san-pham). Với kiểu Định kỳ, xem cách thuê bao vận hành ở [Quản lý thuê bao](ban-hang-thue-bao).
