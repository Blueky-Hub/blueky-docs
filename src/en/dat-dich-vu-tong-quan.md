---
title: What Blueky Booking is and where to start
nav_title: Overview
description: Blueky Booking lets guests book tours, restaurant tables and consultations on your site. See what it does, what it needs and what to read first.
---

Blueky Booking is the addon that lets guests book directly on your site: tours with payment, restaurant tables, food orders and consultation appointments. You switch on the kinds you need and enter hours and prices once. The addon takes care of receiving requests, holding places and sending confirmation emails.

## What Blueky Booking does

The addon has three kinds of booking, and you can switch on several at once. Each kind has its own post type and its own set of fields.

| Kind | Use it for | One post is | What the guest does |
|---|---|---|---|
| **Tours** | Tours with set dates, group pricing and deposits | One tour | Picks a date, guests, pick-up and extras, then pays |
| **Restaurant** | Table bookings and food orders | One restaurant or branch | Picks a date, time and party size, or orders from the menu |
| **Consultation appointments** | Appointments in fixed time slots with no double booking | One consultation service | Picks how to meet, a topic, a date and time |

There is also **Quotes & invoices** (the menu item is called **Quote**): you write a quote for a customer and send a link where they accept it and pay online.

## What it needs

- Blueky plugin running with a License Key entered. Install Blueky Booking from **Blueky → Add-on store**. Without a key the addon cannot be activated.
- The ACF plugin to enter hours, prices and details on each post. Repeating tables (price tiers, pick-up points, itinerary) need ACF PRO; without it those fields are one-line-per-item text boxes.
- WooCommerce is needed for some features, not all of them:

| Feature | Needs WooCommerce |
|---|---|
| Tour booking through the WooCommerce cart and checkout, and the **Bookings** calendar screen | Yes |
| Food ordering and the **Food orders** screen | Yes |
| Table bookings and appointments | No |
| Quotes and invoices | No (without WooCommerce, money is collected through Blueky Lite) |
| Tour booking on a site without WooCommerce | No: prices go on the tour post, and guests pay through Blueky Lite or send a request |

The **Add-on store** card still lists WooCommerce as a plugin Blueky Booking needs. For how money is collected, see [How payment works and what it needs](dat-dich-vu-thanh-toan).

## Where to start

::: steps
@step Choose the booking kinds
Open **Booking settings**, tick the kinds your site takes and the features you want. See [Switch on booking kinds](dat-dich-vu-loai-dat-cho).

@step Create your first post
Add a tour, a restaurant or a consultation service, fill in the price or working hours, then publish. The booking form shows on the post by itself.

@step Follow the bookings
New bookings appear in the **Sales** group of Blueky. Confirm or cancel and the guest gets an email right away.
:::

## What to read next

::: cards 2
- [](dat-dich-vu-loai-dat-cho) {settings} — Switch on kinds, features and tour payment options.
- [](dat-dich-vu-tour-bai-tour) {map-pin} — The Tours group: tour posts, prices, the form, the bookings calendar.
- [](dat-dich-vu-nha-hang) {utensils} — The tables and appointments group: restaurants, consultations, food ordering.
- [](dat-dich-vu-bao-gia-danh-sach) {receipt} — The quotes and invoices group for customers.
- [](dat-dich-vu-thanh-toan) {credit-card} — How money is collected, holds and requirements.
- [](dat-dich-vu-su-co) {wrench} — Common messages and how to fix them.
- [](dat-dich-vu-mcp) {bot} — Manage bookings with AI through MCP.
:::
