---
title: Tuỳ chọn thanh toán thêm cho tour
nav_title: Thanh toán thêm
description: Bật đặt cọc cố định, mức cọc khách chọn, trả khi đi tour, phụ thu, giá theo mùa, giảm đặt sớm và phí cố định, rồi điền ô của chúng ở tab Thanh toán thêm.
---

Ngoài giá cơ bản, mỗi tour có thể thu cọc, tăng giá theo mùa, phụ thu cuối tuần hoặc giảm cho khách đặt sớm. Bạn bật những tuỳ chọn cần dùng ở một nơi, rồi điền số ở tab **Thanh toán thêm** của từng tour. Giá và số tiền trả ngay luôn do máy chủ tính, nên số khách thấy khớp với giỏ hàng và đơn.

## Bật tuỳ chọn

Vào **Cài đặt đặt chỗ**, mục **Tuỳ chọn thanh toán tour** (mục chỉ hiện khi loại Tour đang bật). Tích tuỳ chọn cần dùng rồi bấm **Lưu**. Bỏ tích là tắt: số bạn đã nhập vẫn được giữ. Bấm dấu (?) cạnh mỗi tuỳ chọn để đọc giải thích ngắn.

::: steps
@step Tích tuỳ chọn
Chọn trong bảy tuỳ chọn ở bảng dưới, bấm **Lưu**.

@step Mở một tour
Trong hộp **Blueky Tour Booking** có thêm tab **Thanh toán thêm** với ô của từng tuỳ chọn bạn đã bật.

@step Điền số và lưu tour
Tuỳ chọn có hiệu lực ngay trên form đặt tour của tour đó.
:::

## Bảy tuỳ chọn

| Tuỳ chọn | Ô trong tab Thanh toán thêm | Cách hoạt động |
|---|---|---|
| **Cọc số tiền cố định** | **Tiền cọc**, **Tính theo** (**Mỗi đơn** hoặc **Mỗi khách**) | Số lớn hơn 0 thì dùng thay cho **Đặt cọc (%)**. Không vượt quá tổng tiền. |
| **Khách chọn mức cọc** | **Các mức cọc (%) khách chọn**, ví dụ `30, 50` | Khách chọn một mức hoặc trả đủ. Để trống thì dùng **Đặt cọc (%)**. |
| **Trả khi đi tour** | **Cho trả khi đi tour** | Thêm lựa chọn trả toàn bộ khi đi tour, đơn không thu tiền trực tuyến. |
| **Phụ thu cuối tuần, ngày lễ** | **Phụ thu**, **Tính theo** (**% giá tour**, **Mỗi khách**, **Mỗi đơn**), **Thứ có phụ thu** (mặc định T7 và Chủ nhật), **Ngày lễ có phụ thu** | Cộng thêm vào các thứ và ngày bạn chọn. Mỗi dòng ngày lễ là một ngày `2027-01-01` hoặc một khoảng `2027-02-05 2027-02-12`. 0 hoặc trống là không phụ thu. |
| **Giá theo mùa** | **Giá theo mùa**: **Từ ngày**, **Đến ngày**, **%**, **Tên (khách thấy)** | Tăng hoặc giảm giá tour theo % trong khoảng ngày; số âm là giảm. Hai khoảng trùng nhau thì dùng khoảng ở trên. Không có ACF PRO thì mỗi dòng viết `từ ngày | đến ngày | % | tên`. |
| **Giảm giá đặt sớm** | **Đặt trước ít nhất (ngày)**, **Giảm (%)** | Giảm % khi khách đặt trước đủ số ngày. |
| **Phí cố định** | **Tên khoản phí**, **Số tiền**, **Tính theo** | Cộng một khoản phí mỗi đơn hoặc mỗi khách: vé tham quan, phí dịch vụ. |

## Thứ tự tính tiền

1. Giá tour cơ bản (người lớn và trẻ em).
2. **Giá theo mùa**, rồi **phụ thu**, rồi **giảm đặt sớm**, đều tính trên giá tour chưa gồm dịch vụ thêm.
3. Cộng **dịch vụ thêm**, rồi **phí cố định**.

Khách thấy từng dòng cộng trừ trong phần tổng tiền của form, với nhãn như "Giá theo mùa (+20%)" hoặc "Giảm giá đặt sớm (-10%)".

## Khách chọn cách trả thế nào

Ô **Thanh toán** trên form chỉ hiện khi tour có hơn một cách trả. Các lựa chọn có thể là **Đặt cọc …** (theo mức cọc, số tiền cố định hoặc phần trăm), **Thanh toán 100%** và **Trả khi đi tour**. Lựa chọn đầu là mặc định. Site không thu tiền trực tuyến (không WooCommerce và Blueky Lite chưa bật) thì không hiện ô này: đơn là yêu cầu chờ xác nhận.

::: caution Tiền cọc không hoàn lại
Trên màn sửa đơn WooCommerce của đơn trả cọc có dòng nhắc **Đơn đặt cọc: tiền cọc không hoàn lại**. Bấm hoàn tiền vẫn được, nhưng hệ thống hỏi xác nhận trước.
:::

Cần kiểu tính khác, như giá theo độ tuổi, thì nhờ lập trình viên dùng bộ lọc `blueky_booking_quote`; khi có bộ lọc này, số tiền trên form lấy từ máy chủ nên luôn khớp đơn.

Xem thêm [Giá, ngày, điểm đón và dịch vụ thêm](dat-dich-vu-tour-gia) và [Cách thu tiền và điều kiện](dat-dich-vu-thanh-toan).
