---
title: Switch on booking kinds in Booking settings
nav_title: Enable booking kinds
description: Tick the booking kinds your site takes, switch features on or off and pick tour payment options. Menu items and post types show or hide to match.
---

**Booking settings** is where you decide which kinds of booking your site takes. Each kind you tick adds its own post type and set of fields. Switching a kind off only hides it; existing posts and bookings are kept.

## Open Booking settings

The page has no item of its own in the sidebar. There are three ways in, and only administrators can open it:

- **Blueky → Settings → Blueky Add-ons**, in the **Pages** column of Blueky Booking.
- The small **Booking settings** link at the top of the booking screens: Bookings calendar, Table bookings and appointments, Food orders.
- The **Booking settings** link on the ACF screen that edits the Tour field groups.

## How to use it

::: steps
@step Tick the booking kinds
Choose every kind your site takes: **Tours**, **Restaurant**, **Consultation appointments**. You can tick several at once.

@step Choose the features
Under each kind, untick features you do not need. Features added later are on by default.

@step Pick tour payment options
Tick fixed deposit, deposit choices, pay on the day, surcharges, seasonal prices, early-bird discount or fee. Their boxes show in the **Thanh toán thêm** (Extra payment) tab of each tour. See [Extra payment options](dat-dich-vu-tour-thanh-toan-them).

@step Click Save
Matching menu items show or hide in the sidebar. After saving, an **Add new: …** link appears for each kind you switched on.

@step Edit tour fields in ACF (optional)
Under **Tour fields**, click **Edit in ACF** to rename, reorder, add or delete fields. See [Tour fields](dat-dich-vu-tour-truong-nhap).

@step Add your posts
Create one post per restaurant or service; the booking form shows by itself.
:::

## Kinds and features

| Kind | Features you can switch | Post type it adds |
|---|---|---|
| **Tours** | **Tour booking** (booking form on tours, booking calendar), **Quotes & invoices** | Tour (only added when the site has no `tour` post type yet) |
| **Restaurant** | **Table booking** (table form next to each restaurant), **Food ordering** (menu with cart, pays through WooCommerce) | Restaurant (`bk_restaurant`) |
| **Consultation appointments** | No sub-features | Consultation (`bk_consult`) |

Before the first save, only Tours is on, so sites that already sell tours see no change.

::: note When WooCommerce is missing
Under **Restaurant** a line reads **Food ordering needs WooCommerce**. Under **Tours** a line explains that without WooCommerce prices go on the tour post and guests pay by QR through Blueky Lite (if Blueky Lite is off, guests send a tour booking request).
:::

## Showing the form on your site

Restaurant and Consultation posts show their booking form next to the content by themselves. To place a form on another page, use the shortcode `[bk_reservation id="123"]`. See [Table and appointment forms](dat-dich-vu-form-ban-lich).

When you switch kinds on or off or change a post type, the addon refreshes permalinks once so new post URLs do not return a 404. The default address of restaurant posts is `/nha-hang/…` and of consultation posts `/tu-van/…` on Vietnamese sites; other languages use `/restaurant/…` and `/consultation/…`.

Next, create your first post in [Tour posts and the tour page](dat-dich-vu-tour-bai-tour) or [Restaurants: opening hours and capacity](dat-dich-vu-nha-hang).
