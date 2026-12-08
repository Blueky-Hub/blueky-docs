---
title: The tour booking form and the bk_booking shortcode
nav_title: Tour booking form
description: See how guests pick a date, group size, pick-up and payment on the tour form, how it differs with and without WooCommerce, and where to place the form.
---

The tour booking form shows on the tour page so guests can pick a date, group size, pick-up, extras and how to pay, with the total updating as they choose. This page describes the form so you know what guests see and where the booking goes.

## Where the form appears

- The tour page shows the form in the right-hand column under the heading **Book this tour**.
- To place the form elsewhere, use the shortcode `[bk_booking product="ID"]`. Leave out `product` and the form uses the product linked in the **Form đặt tour** field of the current post.
- Switching the **Tour booking** feature off in [Booking settings](dat-dich-vu-loai-dat-cho) hides the form and also blocks bookings posted directly.
- Administrators see a note when the product or tour post has no price table yet; guests see nothing.

## The fields guests fill in

| Field | Notes |
|---|---|
| **Select date** | Required. The earliest day follows **Đặt trước tối thiểu** (minimum days ahead), the latest is two years out. If the tour limits seats, a line below shows "N seats left". |
| **Start time** | Only shown when the tour has start times to choose from. |
| **Tour type** | **Private tour** or **Join a group**, with a "from … / person" price; only shown when the tour has both. |
| **Adults**, **Children** | Limited by **Số khách tối đa mỗi đơn** (maximum guests per booking). **Children** carries the age note if you entered one. |
| **Price per person** | A section that opens to show the price tiers. |
| **Pick-up address** | **I will send it later**, the ready-made points, or **Other (hotel / address)**. |
| **Extras (optional)** | Tick boxes with prices. |
| **Payment** | Only shown when there is more than one way to pay. See [Extra payment options](dat-dich-vu-tour-thanh-toan-them). |

At the bottom is the total: each line, **Total** and **Pay now**.

## Two ways the booking goes

::: tabs hinh-thuc
@tab Site with WooCommerce
Clicking **Book now** adds the tour to the WooCommerce cart and takes the guest to checkout. The WooCommerce checkout is slimmed down: the address field becomes **Hotel / address** (optional), a **WhatsApp** field is added, and the order notes field becomes **Special requests**. The place-order button reads **Confirm booking**. Each order holds one tour: a new tour replaces the old one in the cart, while other products the guest chose stay.

The booking shows in **Bookings** and in the WooCommerce orders list. See [The bookings calendar](dat-dich-vu-tour-lich).

@tab Site without WooCommerce
The form asks for **Full name**, **Phone / WhatsApp**, **Email** and **Notes** too. The button reads **Book and pay** when Blueky Lite is on, otherwise **Send booking request**. The booking is saved as a reservation, managed on the bookings screen in the **Sales** group; guests pay the deposit or the full amount by QR through Blueky Lite. If Blueky Lite is off, the booking is a request awaiting confirmation.

A place awaiting payment is held for 60 minutes by default. See [Table and appointment bookings](dat-dich-vu-don-ban-lich) and [How payment works and what it needs](dat-dich-vu-thanh-toan).
:::

You can change the button text in the tour's **Chữ trên nút đặt** (button text) field. After sending, the form shows a message on the tour page: **Payment received. Your tour is confirmed…** or **Thank you! We received your booking request…**.

## Protection and limits

- A tour only enters the cart through the booking form. Added any other way (an `?add-to-cart=` link, another plugin), it is removed and the guest is asked to pick a date.
- The seat limit per departure is checked again when the order is created; two guests clicking at the same time cannot take the last seat together. When a tour is full, the form says so and that day stops taking bookings.
- A site without WooCommerce has the same limits as the table form: at most 6 sends per IP per hour, 3 pending bookings per IP, email or phone number, 6 bookings per email per hour and 300 public bookings per day for the whole site. Administrators are exempt.
- If a cart sits long enough that the date has passed, or prices and times have changed, the tour is removed and the guest is asked to book again.
- The form keeps working when the page is cached: a fresh security code is fetched when the guest starts typing.

For unexpected messages, see [Fixing booking messages](dat-dich-vu-su-co).
