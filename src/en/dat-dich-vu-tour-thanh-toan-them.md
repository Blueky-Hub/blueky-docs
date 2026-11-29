---
title: Extra payment options for a tour
nav_title: Extra payments
description: Switch on fixed deposit, deposit choices, pay on the day, surcharge, seasonal prices, early-bird discount and fixed fee, then fill their boxes in a tour.
---

On top of the base price, each tour can take a deposit, raise prices by season, add a weekend surcharge or discount early bookings. You switch on the options you need in one place, then fill in the numbers in the **Thanh toán thêm** (Extra payment) tab of each tour. Prices and the amount paid now are always worked out on the server, so what guests see matches the cart and the order.

## Switch options on

Go to **Booking settings**, section **Tour payment options** (shown only when the Tours kind is on). Tick the options you want and click **Save**. Untick to switch one off: numbers you already entered are kept. Click the (?) next to an option for a short explanation.

::: steps
@step Tick the options
Choose from the seven options in the table below and click **Save**.

@step Open a tour
The **Blueky Tour Booking** box now has a **Thanh toán thêm** tab with boxes for each option you switched on.

@step Fill in the numbers and save the tour
The option takes effect straight away on that tour's booking form.
:::

## The seven options

| Option | Boxes in the Thanh toán thêm tab | How it works |
|---|---|---|
| **Fixed deposit** | **Tiền cọc** (deposit amount), **Tính theo** (**Mỗi đơn** per booking or **Mỗi khách** per guest) | An amount above 0 replaces the deposit percentage. It never exceeds the total. |
| **Deposit choices** | **Các mức cọc (%) khách chọn** (deposit levels), for example `30, 50` | Guests pick one level or pay in full. Leave empty to use the deposit percentage. |
| **Pay on the day** | **Cho trả khi đi tour** (allow pay on tour day) | Adds a choice to pay everything on the tour day; nothing is charged online. |
| **Weekend & holiday surcharge** | **Phụ thu** (surcharge), **Tính theo** (**% giá tour** of tour price, **Mỗi khách**, **Mỗi đơn**), **Thứ có phụ thu** (weekdays, default Saturday and Sunday), **Ngày lễ có phụ thu** (holiday dates) | Adds a charge on the weekdays and dates you choose. Each holiday line is one date `2027-01-01` or a range `2027-02-05 2027-02-12`. 0 or empty means no surcharge. |
| **Seasonal prices** | **Giá theo mùa**: **Từ ngày** (from), **Đến ngày** (to), **%**, **Tên (khách thấy)** (name guests see) | Raises or lowers the tour price by a percentage between two dates; a negative number is a discount. If two ranges overlap, the upper one wins. Without ACF PRO each line is `from date | to date | % | name`. |
| **Early-bird discount** | **Đặt trước ít nhất (ngày)** (book at least N days ahead), **Giảm (%)** (discount) | Percentage off when guests book enough days ahead. |
| **Fixed fee** | **Tên khoản phí** (fee name), **Số tiền** (amount), **Tính theo** (charged by) | Adds a fee per booking or per guest, such as entrance tickets or a service fee. |

## The order of the calculation

1. The base tour price (adults and children).
2. **Seasonal price**, then **surcharge**, then **early-bird discount**, all worked out on the tour price without extras.
3. Then the **extras**, then the **fixed fee**.

Guests see each added or subtracted line in the form's total, with labels such as "Seasonal price (+20%)" or "Early-bird discount (-10%)".

## How guests choose to pay

The **Payment** field on the form only shows when the tour has more than one way to pay. The choices can be **Deposit …** (by level, fixed amount or percentage), **Pay in full** and **Pay on the tour day**. The first one is the default. A site that takes no online payment (no WooCommerce and Blueky Lite off) shows no such field: the booking is a request awaiting confirmation.

::: caution Deposits are non-refundable
On the WooCommerce order screen of a deposit order a note reads **Deposit order: the deposit is non-refundable**. You can still refund, but the system asks you to confirm first.
:::

For a different kind of calculation, such as prices by age, ask a developer to use the `blueky_booking_quote` filter; with that filter the amounts on the form come from the server, so they always match the order.

See also [Prices, dates, pick-up and extras](dat-dich-vu-tour-gia) and [How payment works and what it needs](dat-dich-vu-thanh-toan).
