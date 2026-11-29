---
title: Prices, dates, pick-up and extras for a tour
nav_title: Prices and extras
description: Enter private-tour price tiers, group price, child rates, guest limits, start times, pick-up points and extras in the Blueky Tour Booking box.
---

The **Blueky Tour Booking** box holds everything the booking form needs to work out prices and take bookings. It has the tabs **Giá** (Price), **Ngày & số khách** (Dates and guests), **Điểm đón** (Pick-up) and **Dịch vụ thêm** (Extras), plus a **Thanh toán thêm** (Extra payment) tab when you switch on payment options.

## Where the box is

- Site with WooCommerce: the box is on the tour **product** edit page. The product is the selling side, the tour post is the content side.
- Site without WooCommerce: the box is right on the **tour post**.

A product or post counts as a tour only when it has a private-tour price table or a group price above 0.

## The Giá (Price) tab

| Field | Meaning |
|---|---|
| **Tour riêng: giá / người lớn theo số khách** (private tour: price per adult by group size) | Each line means "up to N guests, this price per person". For example 1 → 40, 5 → 35, 10 → 30. Leave empty to not sell private tours. |
| **Ghép đoàn: giá / người lớn** (group tour: price per adult) | The price when guests join others. Leave empty to offer no group option. |
| **Trẻ em: giá / trẻ theo số trẻ** (children: price per child by number of children) | Price tiers for children. Leave empty to use the ratio below. |
| **Hệ số giá trẻ em** (child price ratio) | Child price is the adult price times this ratio (default 0.5; 0 is free). |
| **Ghi chú trẻ em** (child note) | A hint about age, for example "Under 8 years old". |
| **Đặt cọc (%)** (deposit) | 0 means the guest pays 100%. |

With a separate child price table, private-tour tiers count adults only; without one, they count all guests. Without ACF PRO the private-tour tiers are one text box written as `1:40|5:35|10:30` (maximum guests : price).

## The Ngày & số khách (Dates and guests) tab

| Field | Meaning |
|---|---|
| **Số khách tối đa mỗi đơn** (maximum guests per booking) | Default 10. Counted for one tour booking. |
| **Chỗ mỗi chuyến** (seats per departure) | Total guests across all bookings on the same day (and the same time if the tour has start times). When full, that day takes no more bookings. Leave empty for no limit. |
| **Đặt trước tối thiểu (ngày)** (minimum days ahead) | Default 1. |
| **Giờ khởi hành (ghi chú)** (start time, note) | Text shown under the date picker, for example "Start 8:00 – 9:30 AM". |
| **Giờ khởi hành (người đặt chọn)** (start time, guest picks) | The times guests choose from, separated by commas, for example `08:00, 13:30`. Leave empty if guests need not pick a time. |

Guests can only book up to two years from today.

## The Điểm đón (Pick-up) tab

| Field | Meaning |
|---|---|
| **Hỏi điểm đón** (ask for pick-up) | On by default; the form asks for a pick-up point. |
| **Điểm đón có sẵn** (ready pick-up points) | The list guests choose from (needs ACF PRO). |
| **Cho chọn "Gửi sau"** (allow "send later") | Guests may say they will send the pick-up later (on by default). |
| **Cho chọn "Khác" (tự nhập)** (allow "Other") | Guests type a hotel or address, up to 200 characters (on by default). |

## The Dịch vụ thêm (Extras) tab

Each extra has a **Tên** (name), a **Giá** (price) and **Tính theo** (charged by): **Mỗi đơn** (per booking) or **Mỗi người** (per person). Guests tick them on the form under **Extras (optional)**. Without ACF PRO each line is written `Name|price|per_person` or `Name|price|per_booking`.

The **Chữ trên nút đặt** (button text) field at the end of the tab changes the text on the submit button.

::: note Coupons do not apply to a tour line
The price in the cart is only the amount paid now, so WooCommerce coupons cannot apply to a tour line. Each tour booking always has quantity 1.
:::

## Check that it is right

Open the tour page in a private window and pick a date and group size. The **Price per person** section and the total line must match what you entered. If you are an administrator and the form says the product has no tour price table, or the tour post has no price table, the price table is still empty: see [Fixing booking messages](dat-dich-vu-su-co).

Next, add deposits, seasonal prices or surcharges in [Extra payment options](dat-dich-vu-tour-thanh-toan-them), or see how guests book in [The tour booking form](dat-dich-vu-tour-form).
