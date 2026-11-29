---
title: Blueky Booking MCP abilities for AI assistants
nav_title: MCP abilities
description: The MCP abilities that let an AI assistant view and change booking kinds, handle table bookings, read food orders, write or edit quotes and price a tour.
---

Blueky Booking registers abilities in the AI connection (MCP) so an AI assistant can do some of the work you do on the admin screens. The ability descriptions are written in English because the assistant reads them, not the end user. How to switch MCP on and connect it is in the AI connection part of Blueky.

## The abilities

| Ability | What it does | Permission needed |
|---|---|---|
| `blueky-booking/get-booking-types` | Lists the booking kinds (tour, restaurant, consult), which are on and the post type each uses | Edit posts |
| `blueky-booking/update-booking-types` | Sets the list of kinds that are on (several at once allowed). Switching off only hides; posts and bookings are kept | Administrator |
| `blueky-booking/list-reservations` | Lists table bookings, appointments (and direct tour bookings) by date and time. Defaults to upcoming pending and confirmed ones. Filter by kind, status, place, from and to date | Permission to see bookings |
| `blueky-booking/update-reservation` | Changes a booking's status (pending, confirmed, completed, cancelled, no-show). Confirming or cancelling emails the guest unless `notify` is false | Permission to see bookings |
| `blueky-booking/list-food-orders` | Lists food orders, newest first: number, time, how received, table, restaurant, dishes, guest, total, status. Defaults to today; only exists when the site has WooCommerce | Permission to see WooCommerce orders |
| `blueky-tour/list-quotes` | Lists quotes and invoices: number, status, customer, total, paid, balance, customer link. Filter by kind, status, search text | Permission to see WooCommerce orders |
| `blueky-tour/get-quote` | Reads one document by ID or number, with server-computed totals | Same as above |
| `blueky-tour/save-quote` | Creates or edits a document: customer, tour, lines, fees, discount, tax, how they pay, due dates, notes, language | Same as above |
| `blueky-tour/convert-quote-to-invoice` | Creates a draft invoice from a quote; running it again returns the same invoice | Same as above |
| `blueky-tour/price-tour` | Prices a tour from its price table for a number of adults and children and returns ready-to-use lines for a quote; saves nothing. Without `tour_id` it lists the tours | Same as above |

The statuses for `update-reservation` are `pending`, `confirmed`, `done`, `cancelled`, `no_show`. Quotes and invoices use `draft`, `sent`, `accepted`, `partial`, `paid`, `cancelled`.

## What the AI must ask you first

Abilities that change data are flagged as destructive so the assistant asks you before running them. For Blueky Booking that means `update-reservation` (because cancelling emails the guest) and `save-quote` (because it can record a paid or cancelled status, or replace the whole list of lines). Read-only abilities need no question.

## Tips

- When a tour price table exists, use `price-tour` and then `save-quote`: the price matches the tour booking form.
- To change booking kinds, call `get-booking-types` first to see which are on.
- The settings of restaurants and consultation services live in the `bkb_*` post meta (opening hours, days, time step, session length, capacity, minimum notice, furthest booking…), which Blueky's content abilities can read and write.

See the matching screens in [Table and appointment bookings](dat-dich-vu-don-ban-lich), [Food orders](dat-dich-vu-don-goi-mon) and [Quotes and invoices: the list](dat-dich-vu-bao-gia-danh-sach).
