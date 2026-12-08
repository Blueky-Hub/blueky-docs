---
title: When Blueky Booking sends email and to whom
nav_title: Emails sent
description: The list of emails guests and administrators get for new, confirmed and cancelled bookings, quotes, invoices and tour reminders, and where to set the recipient.
---

Blueky Booking sends email to guests and to you at the important steps of a booking. The table below says when each email goes out, to whom and where to adjust it. Emails go through WordPress's mail function, so the site needs working email sending (SMTP).

## Emails sent to guests

| Email (subject) | When it is sent |
|---|---|
| **[Site name] We received your {table booking, tour booking or appointment} request** | The guest sends the form and the booking is **Awaiting confirmation** |
| **[Site name] Complete your payment to keep your {…}** | The booking is holding a place and waiting for prepayment; the email has the payment link on its own line |
| **[Site name] Your {…} is confirmed** | You click **Confirm**, or the booking confirms itself or is paid in full |
| **[Site name] Your {…} was cancelled** | You click **Cancel** |
| **Quote or Invoice {number} – {site name}** | You click **Save & email customer** |

Booking emails end their subject with the booking date and time, so a guest with several bookings can tell them apart. The body has a summary: restaurant or service, date and time, guests, how to meet, topic, name, contact, notes and prepayment.

A quote or invoice email is written in the **Document language** you chose, and carries the tour date, pick-up, time zone, validity, a **View quote** or **View and pay** button, and a plain text fallback link in case the button does not work.

## Emails sent to you

| Email | When it is sent | Sent to |
|---|---|---|
| **New table booking**, **New tour booking**, **New appointment** | A new booking arrives | The **Email nhận thông báo** (notification email) of the restaurant or service post; empty means the site admin email |
| **Quote/Invoice {number}: customer accepted or paid** | A customer accepts a quote or pays | The site admin email, if **Accept & payment alerts** is on |
| **{N} upcoming tours** | Every morning, when invoices have a tour date within the days you set | The site admin email; set the days in **Tour reminder** |

A new-booking email carries the guest's name and email in **Reply-To**, so you reply straight to the guest. It holds the booking summary, its status and a link to the bookings screen.

## Where to adjust

| What | Where |
|---|---|
| The address that gets new-booking email | The **Email nhận thông báo** field on the restaurant or service post. See [Restaurants: opening hours, capacity and table booking](dat-dich-vu-nha-hang) |
| Auto-confirm or wait for you | The **Tự xác nhận** field on the same post |
| Accept and payment alerts, tour reminder | The **Settings** tab of the Quotes screen. See [Quote and invoice settings](dat-dich-vu-bao-gia-cai-dat) |

Only **Confirm** and **Cancel** on the bookings screen email the guest; changing to **Completed**, **No-show** or **Back to pending** does not. A booking that cancels itself after the prepayment hold runs out also sends no email to the guest.

For tour bookings through WooCommerce, guests also get WooCommerce's usual order emails; Blueky Booking does not change them apart from adding the **Food order** line to food order emails.

See also [Table and appointment bookings](dat-dich-vu-don-ban-lich) and [Fixing booking messages](dat-dich-vu-su-co) if mail does not arrive.

Strange mail going to addresses that are not your customers': see [Email: who sends what](email-tong-quan).
