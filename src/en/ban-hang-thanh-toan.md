---
title: Manage payments in the Payments tab
nav_title: Manage payments
description: See, filter and handle each payment: copy the link, email it again, mark it as paid, cancel, reopen, or re-run the actions that follow a payment.
---

The **Payments** tab (Blueky → Sales → Payments) lists every payment request, newest first, 20 per page. From here you open a payment to see whether the money has arrived and to handle it when needed.

## How to use it

::: steps
@step Find a payment
Pick a status or type some content in **Search content**, then press **Filter**. Press **Clear filter** to go back to the full list.

@step Open the details
Click a code to see the amount, the customer and the payment **History**.

@step Send the link again
Not paid yet? Press **Copy link** and message the customer, or press **Email the link again** (shown only when the payment has a valid email).

@step Paid another way
Got cash or a transfer outside SePay? Press **Mark as paid**. A confirmation box asks again because there is no SePay transfer behind it.

@step Cancel or reopen
Press **Cancel** on a payment you no longer need. A cancelled payment can be reopened with **Reopen**.
:::

::: tip
Payments made through SePay turn to **Paid** by themselves, so you do not need to do anything.
:::

## The columns in the list

| Column | What it shows |
|---|---|
| **Code** | The payment code (prefix plus number); click to open the details. A payment not yet paid has a **Mark as paid** button |
| **For** | What the payment is for, plus its source when something else created it (a product, a subscription, another addon) |
| **Customer** | Name and email |
| **Amount** | The total; a partly paid one adds a "received …" line |
| **Status** | See the table below |
| **Created** | Date and time created |

## Payment statuses

| Status | Meaning |
|---|---|
| **Awaiting payment** | Nothing received yet |
| **Partly paid** | Part of the money arrived, some is still due |
| **Paid** | The full amount arrived |
| **Cancelled** | Can be reopened |
| **Test** | Created while test mode was on, no real money |
| **Follow-up pending** | The money arrived but the follow-up (booking confirmation, subscription renewal, receipt email) has not finished |

## One payment in detail

The details page shows the amount (with what was received and what is still due), the **Payment link** with the **Copy link** and **Open payment page** buttons, the customer, **Note for customer**, **Created from**, the creation date and the payment date. The buttons change with the status:

- **Awaiting payment** or **Partly paid**: **Mark as paid**, **Email the link again**, **Cancel**.
- **Cancelled**: **Reopen**.
- **Follow-up pending**: **Re-run paid actions**. The system retries by itself a few times; read the error in **History**, then press this button to run it again.
- Any payment not yet paid: **Move to trash**. A paid payment cannot be moved to the trash.

::: caution Cancelled payments
You cannot mark a cancelled payment as paid directly: press **Reopen** first. If money arrives for a cancelled payment, the site notes it in **History**, tells the people listed in **Notify when paid**, and you check it and refund by hand if needed.
:::

## On the Blueky Overview

The Payments card on the Blueky Overview shows whether SePay is ready (**Not set up** if not), whether **Test mode** is on, how many payments are awaiting payment, and a **New payment request** button.

## Next step

No payments yet? [Create a payment request](ban-hang-tao-yeu-cau). Money arrived but the payment did not change? See [Check bank transfers](ban-hang-giao-dich). To see what customers get when they receive a link, read [What customers get](ban-hang-khach-nhan-gi).
