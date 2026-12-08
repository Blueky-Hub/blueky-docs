---
title: Email sending overview for a Blueky site
nav_title: Overview
description: Which emails Bookings, Support, Sales and Automations send, where to switch them off, and which page to read when customers get no mail or strangers get it.
---

A Blueky site sends email in several places: a customer who books a tour gets a confirmation, a customer who opens a support ticket gets a reply, a customer who pays gets a receipt, and automations send reminders. Each part has its own switches, so when a strange email appears, the first job is to find out which part sent it.

## How the site sends email

Blueky Booking, Blueky Support and Blueky Lite send email with WordPress's own mail function. Whether the mail reaches the customer's inbox depends on how the site sends it and on your domain's DNS records. If a customer says they got nothing, or the mail lands in spam, see [Email not reaching customers or landing in spam](email-khong-toi-khach).

## What each part of Blueky sends

| Part | Mail to customers | Mail to you | Turn on, off or change in | Details |
|---|---|---|---|---|
| Bookings | Request received, pay to hold, confirmed, cancelled, quote or invoice | New booking, customer accepted or paid a quote, tour departing reminder | **Notification email** and **Auto-confirm** on the restaurant or service post; the **Settings** tab of Quotes | [When Blueky Booking sends email and to whom](dat-dich-vu-email) |
| Customer support | Ticket received, new reply, status change, ticket auto-closed | New ticket, customer reply, ticket assigned, new Live chat message | The **Notification emails** card in support settings (six switches, all on by default) | [Support ticket notification emails](ho-tro-khach-hang-email-thong-bao) |
| Sales | Payment request, receipt, subscription mail (new, renewal, due, suspended, ended) | Payment received | **Email to customers** and **Notify when paid** in Sales settings | [What customers see and get when they pay](ban-hang-khach-nhan-gi) |
| Automations | Abandoned-cart email and the automations you build | None | Each automation, which runs only after you turn it on | [Use AI and email automation with Sales](ban-hang-ai-funnelkit) |

WooCommerce orders (for example a tour booked through WooCommerce) also send WooCommerce's usual order emails. Blueky does not change them.

## A strange or missing email: which page to read

| You see | Common cause | Read |
|---|---|---|
| Customers get no mail, or it lands in spam | The site's mail sending is not reliable, authentication DNS records are missing | [Email not reaching customers or landing in spam](email-khong-toi-khach) |
| Mail log full of abandoned-cart emails to strangers | A bot adds items to the cart and types junk emails | [Stop bot spam triggering abandoned-cart emails](email-chan-spam-gio-bo-do) |
| A real customer sees a "too many attempts" message on a booking form | They hit the form's anti-spam limit | [Fixing common booking messages](dat-dich-vu-su-co) |
| You do not know which part sent an email | Match the email's subject to the table above | The pages in the **Details** column |

## Which forms Blueky protects against spam

Blueky already blocks spam in its own forms:

| Where | Blocked with | Limit |
|---|---|---|
| Restaurant table and consultation forms | Hidden trap field, nonce | 6 submissions per hour per IP |
| Tour pricing and quotes | Per-IP limit | 60 requests per minute per IP; people who can edit posts are not limited |

The WooCommerce checkout and cart are not managed by Blueky, so those limits do not apply there. A bot can add items to the cart and type junk emails to trigger abandoned-cart mail; how to block it is in the [bot spam page](email-chan-spam-gio-bo-do).

## Keep reading

- Mail not reaching customers: [Email not reaching customers or landing in spam](email-khong-toi-khach).
- Mail reaching strangers because of bots: [Stop bot spam triggering abandoned-cart emails](email-chan-spam-gio-bo-do).
