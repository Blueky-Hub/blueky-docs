---
title: Table and appointment bookings and how to confirm them
nav_title: Confirm bookings
description: View table, consultation and non-WooCommerce tour bookings by day, filter by kind or status, then confirm, cancel or close each booking.
---

The bookings screen gathers every request sent from the table and consultation forms (and tour bookings on a site without WooCommerce) into one list by day. You confirm or cancel each one, and the guest gets an email right away.

## Open the screen

Go to **Blueky → Sales** and choose the bookings item. Its name changes with the kinds that are on:

| What is on | Item name |
|---|---|
| Only Restaurant | **Table bookings** |
| Only Consultation appointments | **Appointments** |
| Restaurant and Consultation | **Tables & appointments** |
| Direct tour booking too (site without WooCommerce) | **Bookings** (when only one kind is on, the name is **Tour bookings**) |

When only one kind is on, the item folds into that kind's own item. On the Blueky **Overview** a card sums up today's, upcoming and awaiting-confirmation counts.

## How to use it

::: steps
@step See new requests
Upcoming bookings are listed by day; new ones show **Awaiting confirmation**.

@step Filter if needed
Pick a kind, a status or **All**, then click **Filter**.

@step Confirm or cancel
Click **Confirm** or **Cancel**; the customer gets an email right away.

@step Close the booking
After the visit, mark it **Completed** or **No-show**.
:::

::: tip Contact quickly
Tap the phone number or email in the booking to contact the customer directly.
:::

## Filters

| Filter | Choices |
|---|---|
| Kind | **All kinds**, or one kind that is on |
| Status | Default **Pending + confirmed** (or **All statuses** when viewing all), or one specific status |
| When | **Upcoming** (default), **Today**, **All (newest date first)** |

The list shows at most 300 bookings. When none match, the screen says **No bookings match these filters** with a **Clear filters** button.

## The columns

| Column | Content |
|---|---|
| **Time** | Booking time; each day has its own heading row |
| **Booked by** | Name, phone and email (click to call or write) |
| **Details** | Restaurant or service name and party size; for consultations the way to meet and topic; for tour bookings the detail lines |
| **Notes** | What the guest wrote |
| **Status** | The status label, the prepayment amount and whether it is paid, and the buttons to change status |

## Statuses and the buttons

| Status | Buttons shown |
|---|---|
| **Awaiting confirmation** | **Confirm**, **Cancel** |
| **Confirmed** | **Completed**, **No-show**, **Cancel** |
| **Completed** | **Confirm** (reopen) |
| **No-show** | **Confirm** |
| **Cancelled** | **Back to pending** |

- Only **Confirm** and **Cancel** email the guest. The other statuses send no email.
- Clicking **Cancel** or **No-show** asks you to confirm first.
- **Awaiting confirmation** and **Confirmed** bookings hold their place. Cancelled, completed and no-show bookings release it.
- A booking waiting for prepayment past its hold releases the place straight away, then cancels itself later without emailing the guest.

## Tour bookings on a site without WooCommerce

The **Tours** kind shows in the kind filter when the site has no WooCommerce. The **Details** column of a tour booking lists the lines: tour date, tour type, adults, children, pick-up, extras, tour total, amount paid now and the balance. If the booking has a prepayment, the amount carries a link that opens the payment in Blueky Lite.

See also [Table and appointment forms](dat-dich-vu-form-ban-lich), [Emails sent](dat-dich-vu-email) and [How payment works and what it needs](dat-dich-vu-thanh-toan).
