---
title: What customers see and get when they pay
nav_title: What customers get
description: The payment page with its VietQR code, the customer's subscription page and the emails Sales sends, when each one goes out and how to switch them off.
---

Customers never enter the admin area. They get a link, open the payment page, scan the code and receive emails. This page describes exactly what they see, so you know what to tell them when they ask.

## The payment page

The payment link looks like `/?bk_pay=<number>&k=<key>` and only someone with the link can open it (the key is inside the link). Search engines do not index the page. You get the link from **Copy link** in the payment details.

A payment awaiting money shows:

- The payment code, what it is for, the customer name, the amount and the status.
- A QR code under **Scan with any banking app**. The VietQR code is built on your site; no image is loaded from an outside service.
- The details for a manual transfer: **Bank**, **Account number**, **Account holder**, **Amount** (or **Amount still due** after a partial payment) and **Transfer content**, each with a **Copy** button.
- A reminder to keep the transfer content exactly as shown so the payment is confirmed automatically.

The page asks the site every 5 seconds for the first 2 minutes, then every 15 seconds (it stops after about 30 minutes; reloading the page starts it again), and reloads when the payment changes status. A bank transfer can take a few minutes; if the money has not shown up, the page tells the customer to keep the receipt and contact you with the transfer content.

Other states: a paid payment shows "Payment received. Thank you." and a **Continue** button if you set **After paying, go to**; a cancelled one shows a notice asking the customer to contact you; with SePay not switched on it shows "Online payment is not available right now. Contact us.".

::: note Test payments
A payment created in test mode has no QR code. A logged-in administrator sees the **Simulate paying** and **Simulate paying half** buttons; everyone else only sees a note that only administrators can simulate.
:::

## The subscription page

Every subscription has its own link (`/?bk_sub=<number>&k=<key>`, found under **Customer link** in the subscription details). The customer sees the status, the price, the end date or **Next payment due**, **Periods paid**, a **Pay … now** button when a payment is waiting, the payment history, and can press **Cancel renewal** or **Turn renewal back on**. See also [Manage subscriptions](ban-hang-thue-bao).

## Emails that are sent

Emails go out through WordPress mail, with a subject of the form "Site name – subject"; a test payment adds "[TEST]" at the start. Customer emails are sent only when **Customer emails** is on in [Sales settings](ban-hang-cai-dat).

| Email | Subject | When it is sent |
|---|---|---|
| Payment request | Payment request | When you create a request and choose to send it, or press **Email the link again** |
| Receipt | Payment received | When the payment gets the full amount |
| New subscription | Your subscription | Right after signing up, with the first payment link |
| Trial started | Your trial has started | When the subscription enters its trial |
| Renewal | Renewal payment | When the next period's payment is created, ahead of the due date by **Bill before due** |
| Due | Payment due today | On the due date, when the subscription becomes **Overdue** |
| Suspended | Subscription suspended | When the grace period is over |
| Ended | Subscription ended | When the subscription ends |
| Site owner alert | Payment received | When money arrives, sent to the addresses in **Notify when paid**, with a link to open the payment in Blueky |

Subscription emails all carry a **Manage your subscription** link and a **Pay now** button when a payment is waiting. If you choose **Sent by FunnelKit Automations** for **Subscription emails**, Blueky Lite stops sending the subscription emails (receipts are still sent by Blueky Lite).

::: caution Customers who sign up on the site
When a customer who is not logged in buys or subscribes with a form on a page, the site does not email a payment request or start a trial email to the address they just typed (so it cannot be abused to mail other people). The customer is sent straight to the payment page or subscription page. The receipt after the money arrives is still sent.
:::

## Next step

To put a buy or subscribe form on a page, see [Products and shortcodes](ban-hang-san-pham). To handle a payment a customer asks about, open it in [Manage payments](ban-hang-thanh-toan).
