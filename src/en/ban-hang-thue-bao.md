---
title: Manage subscriptions and recurring payments
nav_title: Subscriptions
description: A subscription creates a new payment each period, emails a QR link before it is due and suspends when overdue. Track, mark paid, change the date, cancel or end.
---

The **Subscriptions** tab (Blueky → Sales → Payments) follows your recurring charges. A bank QR code cannot charge a customer automatically, so each period is a new payment the customer scans to pay: paid on time means the subscription is renewed.

The tab is shown only when **Recurring payments** is on in [Sales settings](ban-hang-cai-dat).

## How to use it

::: steps
@step Make a plan
Press **Plans** on this tab: it opens the [Products](ban-hang-san-pham) list filtered to the **Recurring** kind. Add a recurring product and set the price per period, for example 300,000 ₫ a month.

@step Let customers sign up
Put `[bk_subscribe plan="ID"]` in a Shortcode block on any page.

@step Or bill one customer
In **New request**, choose **Recurring**: your own price and period for that customer.

@step It renews itself
Before each due date the customer gets a QR payment link by email.

@step Unpaid?
After the grace period it is suspended, then ended. Paid in cash? Press **Mark this period paid**.
:::

::: tip
You can press **New subscription** right on this tab. It opens the **New request** form with the **Recurring** type.
:::

## The subscription list

It has a status filter, a **Search content** box, a **Filter** button, **Plans** and **New subscription**. The columns are **Subscription**, **Customer**, **Price**, **Status**, **Valid until** and **Periods**.

## The life of a subscription

| Status | Meaning | Customer has access |
|---|---|---|
| **Awaiting first payment** | The first period is not paid yet | No |
| **Trial** | In the trial time | Yes |
| **Active** | Still valid | Yes |
| **Overdue** | Past the end date, within the grace period | Yes |
| **Suspended** | Grace period over, access removed; pay to use it again | No |
| **Renewal cancelled** | A paid period still works until it ends, then it ends | Yes |
| **Ended** | Ended for good, access removed | No |

The site checks subscriptions every 15 minutes and follows the three numbers in [Sales settings](ban-hang-cai-dat):

1. **Bill before due** days before the end date: it creates the next period's payment and sends the **Renewal payment** email.
2. On the end date: the subscription becomes **Overdue** and the **Payment due today** email goes out.
3. When the **Grace period** is over: it becomes **Suspended**, access is removed, and the **Subscription suspended** email goes out.
4. **End if unpaid** days after the end date: it becomes **Ended** and the **Subscription ended** email goes out.

A subscription **Awaiting first payment** for more than **End if unpaid** days after it was created also ends by itself. When the customer pays, the new end date continues from the old one if the subscription still had access, and counts from today if it was suspended. A subscription with a fixed number of periods ends after the last one is used.

## One subscription in detail

Click the name to see the **Price**, **Valid until**, periods paid, **Customer**, **Access while active**, **Customer link** (the customer sees the status, pays and cancels renewal there), **Created from**, the payments and the **History**. The buttons:

| Button | What it does | Shown when |
|---|---|---|
| **Mark this period paid** | Records the current period as paid (cash, a transfer outside SePay) | Not ended and periods not used up |
| **Bill next period now** | Creates the next period's payment right away | Trial, Active, Overdue, Suspended |
| **Email the link again** | Emails the waiting payment again | A payment is waiting and there is an email |
| **Change end date** | Pick a new end date, then press the button | Trial, Active, Overdue, Suspended. A date in the future moves an overdue or suspended subscription back to Active |
| **Turn renewal back on** | Turns renewal back on before it ends | Renewal cancelled |
| **Cancel renewal** | A paid period runs to its end; an unpaid one ends now | Awaiting first payment, Trial, Active, Overdue, Suspended |
| **End now** | Ends it and removes access, cannot be undone | Not ended |
| **Run due-date check** | Runs the due-date check right away, for testing | Test subscriptions |

::: caution End now
**End now** removes the customer's access and cannot be undone. A confirmation box asks again first.
:::

## Next step

Define the price and period in [Products and shortcodes](ban-hang-san-pham). See the emails customers get in [What customers get](ban-hang-khach-nhan-gi). To let FunnelKit send the subscription emails, read [AI and FunnelKit](ban-hang-ai-funnelkit).
