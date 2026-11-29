---
title: The bookings calendar: tour orders by tour date
nav_title: Bookings calendar
description: See tour orders as a month Calendar or a List, filter Upcoming or All bookings, open an order and see the balance still due after a deposit. Needs WooCommerce.
---

**Bookings** lines tour orders up by tour date so you can see which tours run each day, how many guests and what each guest still owes. This screen needs WooCommerce, because tour orders are WooCommerce orders. A site without WooCommerce views tour orders in [Table and appointment bookings](dat-dich-vu-don-ban-lich).

## Open the screen

Go to **Blueky → Sales → Bookings**. The item only shows when the Tours kind and the **Tour booking** feature are on, and the user may view WooCommerce orders. On the Blueky **Overview** a card sums up upcoming bookings and the next tour date.

## How to use it

::: steps
@step Pick a view
Calendar shows bookings by tour date; List shows them as a table. The choice is remembered per user and defaults to Calendar.

@step Move between months
In Calendar, use the arrows **‹** and **›** to change month, **Today** to come back.

@step Filter the list
In List, choose **Upcoming** or **All bookings**.

@step Open a booking
Click a booking to see guests, pick-up point and extras on the WooCommerce order page.

@step Check money to collect
The **Balance due** column shows what the customer still has to pay after the deposit.
:::

::: tip Label colours
Green is paid or processing, yellow is waiting for payment or on hold, red is cancelled or refunded.
:::

## The Calendar view

- Each day cell shows up to three bookings; from the fourth on they fold into a **+N more** line you can open.
- Each booking shows the start time (if any), tour name, guest count, who booked it and its status. Cancelled bookings sit last in the day.
- The top of the calendar shows the **bookings · guests this month** total (cancelled ones are not counted).
- Under the calendar a colour key reads **Paid / processing**, **Pending / on hold**, **Cancelled / refunded**.
- On a phone the calendar turns into a list by day, covering only the days of the month that have bookings.
- The **All WooCommerce orders** button opens WooCommerce's full orders list.

The calendar loads at most 500 orders per view; at that limit the screen says **Showing only the first 500 orders of this view** because some may be hidden.

## The List view

| Column | Content |
|---|---|
| **Order** | Order number, click to open |
| **Tour date** | Date and start time. A tour with a seat limit also shows a "booked / seats per departure" label on the **Upcoming** tab |
| **Booked by** | Name of the person who paid |
| **Tour** | Tour name |
| **Total** | Order total |
| **Balance due** | What is left after the deposit, or a dash |
| **Status** | Order status, named by WooCommerce |

The **Upcoming** tab only holds orders with a tour date from today that are not cancelled, failed or refunded; the **All bookings** tab loads the latest 100 orders that have a tour date.

::: note WooCommerce not active
If WooCommerce is not running, the calendar says **WooCommerce is not active, so tour orders cannot be listed. An empty calendar does not mean there are no bookings.**
:::

Next, read how [The tour booking form](dat-dich-vu-tour-form) creates these orders, or write a [quote for a customer](dat-dich-vu-bao-gia-danh-sach) before they book.
