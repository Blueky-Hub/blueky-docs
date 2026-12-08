---
title: How payment works, holds and WooCommerce requirements
nav_title: Payments and holds
description: Which bookings take money through WooCommerce or Blueky Lite, when WooCommerce is required, how long a place is held and what happens if a guest never pays.
---

Blueky Booking collects money in two ways: the WooCommerce cart and checkout, or the Blueky Lite QR payment page when the site does not use WooCommerce. This page tells you which feature takes which route, what it needs, and how long a place is held while the guest has not paid.

## How each feature collects money

| Feature | How money is collected | Needs |
|---|---|---|
| Tour booking, site with WooCommerce | WooCommerce cart and checkout, any WooCommerce payment gateway | WooCommerce, a tour product with a price table |
| Tour booking, site without WooCommerce | Blueky Lite QR page; with Blueky Lite off, the booking is a request awaiting confirmation | Blueky Lite to take money |
| Table bookings and appointments with prepayment | Blueky Lite QR page | Blueky Lite on with a payment provider |
| Table bookings and appointments without prepayment | No payment up front; you confirm the booking | Nothing |
| Food ordering | WooCommerce checkout | WooCommerce |
| Quotes and invoices | A WooCommerce order (with WooCommerce) or a Blueky Lite QR page (without) | WooCommerce or Blueky Lite |
| Recurring quotes | A subscription through Blueky Lite | Blueky Lite ready to bill by subscription |

When the site has no WooCommerce, administrators may use the **Quote** screen even though they cannot view WooCommerce orders.

## Tour booking with WooCommerce

The guest clicks **Book now**, the tour goes into the cart and the guest pays on the WooCommerce checkout. The amount in the cart is exactly the amount **paid now**: the whole tour price, or the deposit if the tour takes one. The rest is stored on the order as **Balance due** so you can follow it in [The bookings calendar](dat-dich-vu-tour-lich).

- WooCommerce coupons do not apply to a tour line.
- Deposits are non-refundable: the order edit screen says so and asks you to confirm before a refund.
- A WooCommerce order in **Pending payment** holds its place for the number of minutes in WooCommerce's hold-stock setting, 60 if that is empty. After that the order no longer holds the place.
- For a tour with a seat limit per departure, seats are checked again when the order is created; two guests clicking at once cannot take the last seat together.

## Bookings paid through Blueky Lite

On a site without WooCommerce, with Blueky Lite, the prepayment goes like this:

::: steps
@step The guest sends the form
The addon creates the booking as **Awaiting confirmation** and a payment in Blueky Lite.

@step The guest scans the QR code
The guest is taken to the payment page. The booking holds its place while it waits.

@step The money arrives in full
The booking confirms itself and the guest gets a confirmation email.

@step Hold runs out unpaid
The place is released straight away. Every 15 minutes a background task cancels the expired bookings and their payments, without emailing the guest. A booking that has been partly paid is left for you to handle.
:::

If a guest pays after the hold ran out and the place is now full, the booking does not confirm itself: it stays **Awaiting confirmation** and the payment carries a note so you can confirm it by hand or refund. If a guest pays after the booking was cancelled, the payment also carries a note so you can re-book or refund.

Hold time: table and appointment bookings use the **Giữ chỗ chờ thanh toán (phút)** (hold while waiting for payment) field of each post (5 to 1440, default 30); tour bookings without WooCommerce hold 60 minutes by default. The prepayment amount is set in **Số tiền trả trước (VND)** and **Tính theo** on the restaurant or service post; see [Restaurants: opening hours, capacity and table booking](dat-dich-vu-nha-hang).

::: note The hint on the prepayment field
The **Số tiền trả trước (VND)** field carries a hint that the feature is meant for sites without WooCommerce. Blueky Lite must be on with a payment provider, otherwise the form behaves as if there were no prepayment.
:::

## Quotes and invoices

With WooCommerce, each time a customer clicks to pay, the addon creates a WooCommerce order for that amount (shown in the **Payment orders** block of the document); a paid order is added to **Paid**. Without WooCommerce, the payment is created in Blueky Lite and shown in the **QR payments** block. A two-payment document collects payment 1 (deposit) and then payment 2; a recurring document collects period by period. Details are in [The customer's quote page](dat-dich-vu-bao-gia-trang-khach).

If you need everything to go through WooCommerce, start from [Switch on booking kinds](dat-dich-vu-loai-dat-cho) and check the features that need WooCommerce in the table at the top of this page.
