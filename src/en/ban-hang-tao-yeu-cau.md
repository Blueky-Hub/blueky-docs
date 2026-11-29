---
title: Create a payment request
nav_title: Create payment request
description: Enter the amount, what it is for and the customer details, then create a one-time or recurring payment request and send the link by email or message.
---

The **New request** tab (Blueky → Sales → Payments) creates a charge for one customer: one-time, or recurring (a subscription). When you create it you get a payment link to send to the customer.

## How to use it

::: steps
@step Amount and purpose
Enter the **Amount (VND)** and **For**, the reason for the charge, for example "Deposit for the 2-day trek".

@step Customer details
**Customer name**, **Email** and **Phone** help you know who paid.

@step Add a note
Optional: **Note for customer** is a short message shown on the payment page.

@step Page after paying
Optional: **After paying, go to** is the address the **Continue** button on the paid page leads to.

@step Create and send
Tick the email box if you want, then press **Create payment request**.
:::

::: tip
No email for the customer? Open the payment you just created, press **Copy link** and message it to them.
:::

## The fields in the form

| Field | What it does |
|---|---|
| **Type** | **One-time** or **Recurring**. Shown only when **Recurring payments** is on in [Sales settings](ban-hang-cai-dat) |
| **From a product** | One-time: pick a product to fill in the purpose and amount. **— Custom —** to type your own |
| **From a plan** | Recurring: pick a plan to fill in the price and period |
| **Amount (VND)** | Digits only, for example 500000 |
| **For** | Required; the customer sees it on the payment page |
| **Price per period (VND)**, **Every**, **Number of periods**, **One-time fee** | Recurring only. The period is in Day, Week, Month or Year. **Number of periods** 0 means until cancelled. **One-time fee** is added to the first period only |
| **Starts** | Recurring: the first period starts on this day, or when paid, if later |
| **Customer name**, **Email**, **Phone** | Customer details |
| **Note for customer** | A message sent along |
| **After paying, go to** | The address for the **Continue** button |
| **Email the payment link to the customer** | Defaults to the **Customer emails** setting |

The create button is **Create payment request** (One-time) or **Create subscription** (Recurring).

## Limits

- The amount must be above 0 and no more than 10,000,000,000 dong (this catches typing mistakes).
- With no amount or no purpose the site says "Enter an amount in VND greater than 0." or "Say what the payment is for." and creates nothing.
- The email is sent only when you entered a valid email address.
- A payment created while **Test mode** is on is marked **Test** and takes no real money.

## After you create it

The site says "Payment request created. Send the link to your customer." and opens the payment details; for Recurring it opens the subscription details ("Subscription created. The customer gets the first payment link.").

## Next step

Follow the payment in [Manage payments](ban-hang-thanh-toan). To sell the same thing again and again, define it in [Products and shortcodes](ban-hang-san-pham). For Recurring, see how a subscription runs in [Manage subscriptions](ban-hang-thue-bao).
