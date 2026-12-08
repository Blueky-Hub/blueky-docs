---
title: Who sends which email on a Blueky site
nav_title: Overview
description: Which source sends which email (Booking, Support, Sales, Automations), the page to read for each, and how to stop bots triggering mail to strangers.
---

A Blueky site sends email from several sources, and each has its own switches. Knowing where a message comes from is the first step when a customer gets a strange email, gets several at once or gets none.

## Who sends what

| Source | What it sends | Read |
|---|---|---|
| Blueky Booking | New booking, confirmation, cancellation, quote, invoice, tour-day reminder | [When Blueky Booking sends email and to whom](dat-dich-vu-email) |
| Customer support | New ticket, reply, status change, assignment | [Support ticket notification emails](ho-tro-khach-hang-email-thong-bao) |
| Sales (Blueky Lite) | Payment link, receipt, subscription mail | [What customers see and get when they pay](ban-hang-khach-nhan-gi) |
| Blueky Automations | Abandoned-cart email and the automations you build | [Use AI and email automation with Sales](ban-hang-ai-funnelkit) |

Abandoned-cart email is sent by the automations in Blueky Automations. If you get this kind of mail, check the automations that are turned on there.

## Spam sends email to strange addresses

A bot can type junk emails into a form or checkout, and automatic email then goes to that address. Blueky already blocks this in its own booking forms:

| Where | Blocked with | Limit |
|---|---|---|
| Restaurant table and consultation forms | Hidden trap field, nonce | 6 submissions per hour per IP |
| Tour pricing and quotes | Per-IP limit | 60 requests per minute per IP; people who can edit posts are not limited |

The WooCommerce checkout and cart are not managed by Blueky, so those limits do not apply there. How to block spam there is in [Stop bot spam triggering abandoned-cart emails](email-chan-spam-gio-bo-do). A real customer who hits a form limit sees a "too many attempts" message; how to handle it is in [Fixing common booking messages](dat-dich-vu-su-co).

## Next steps

- Customers get no mail or it lands in spam: [Email not reaching customers or landing in spam](email-khong-toi-khach).
- Mail log full of strange emails: [Stop bot spam triggering abandoned-cart emails](email-chan-spam-gio-bo-do).
