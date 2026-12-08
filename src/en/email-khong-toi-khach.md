---
title: Email not reaching customers or landing in spam
nav_title: Email not reaching customers
description: Customers do not get booking, quote, support or payment emails, or they land in spam. How to find the cause and fix SMTP, SPF, DKIM and DMARC.
---

Blueky Booking, Blueky Support and Blueky Lite send email with WordPress's own mail function. Mail only reaches customers when the site has a reliable way to send it: if customers get nothing or find mail in spam, the cause is almost always how the site sends mail and the DNS records of your domain, not the message itself.

## Find which source sends the mail

Each source has its own switches and list of emails, so check that the email is actually turned on before hunting for a delivery fault:

- Bookings, quotes, tour-day reminders: [When Blueky Booking sends email and to whom](dat-dich-vu-email). Only **Confirm** and **Cancel** email the customer; other statuses do not.
- Support tickets: [Support ticket notification emails](ho-tro-khach-hang-email-thong-bao). All six switches may be off.
- Payments and subscriptions: [What customers see and get when they pay](ban-hang-khach-nhan-gi).

If the mail comes from FunnelKit, see [Email overview](email-tong-quan).

## How the site sends mail

1. Install an SMTP plugin or a mail service (a transactional mail provider over SMTP or API) and send a test message to your own inbox.
2. Use a sender address on your site's domain (for example `[email protected]`), not a Gmail or Yahoo address.
3. Send a test to an address at a different provider, then check whether it lands in the inbox or in spam.

Hosting servers often send mail directly from a shared IP address, which is very likely to be filed as spam. Sending through a dedicated mail service is the most effective fix.

## DNS records that authenticate your domain

For the domain of your sender address, the mail provider gives you records to add where you manage DNS:

| Record | What it does |
|---|---|
| **SPF** | Says which servers may send mail for your domain |
| **DKIM** | Signs the mail so the receiving inbox can tell it was not changed |
| **DMARC** | Tells the receiving inbox what to do when SPF or DKIM do not match |

Add exactly the records the provider gives you, wait for DNS to update (usually a few hours), then send the test again.

## Mail blocked at the provider

If the provider's log shows mail as suppressed, that address bounced or reported spam before, so the provider no longer sends to it. Ask the customer for another address, or remove the address from the block list if you are sure it is correct.

## Next steps

If customers get too many emails or they arrive in a burst, see [Email in bursts and WP-Cron scheduling](email-gui-don-wp-cron). If mail goes to strange addresses, see [Stop spam abandoned-cart emails from bots](email-chan-spam-gio-bo-do).
