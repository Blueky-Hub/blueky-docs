---
title: Check bank transfers
nav_title: Bank transfers
description: The Bank transfers tab logs the latest 50 SePay transfers reported to your site and shows which payment each one matched, or why it did not match.
---

The **Bank transfers** tab (Blueky → Sales → Payments) is a log of the bank money SePay reported to your site: the latest 50 transfers. When money was sent but the payment did not change status, this is where to find out why.

## How to use it

::: steps
@step See incoming money
Each row is a bank transfer SePay reported to this site, with its **Time**, **Amount** and **Transfer content**.

@step Match to a payment
Click the code in the **Payment** column to open the matched payment.

@step Check the result
"No matching payment" means the transfer content has no valid code.

@step Fix unmatched money
Open that customer's payment and press **Mark as paid**.
:::

::: tip
The **Last webhook** line shows when SePay last reported and what happened. Nothing new for a long time? Check the Settings tab ([Connect SePay](ban-hang-ket-noi-sepay)).
:::

## What the Result column means

| Result | Meaning |
|---|---|
| **Paid** | The payment received the full amount and became Paid |
| **Partly paid** | Part of the money arrived, the payment is still short |
| **Overpaid** | The customer sent more than due, or sent more for a payment already paid |
| **Duplicate** | SePay resent a transfer already counted, so it is not counted twice |
| **Busy, provider retries** | The payment is being handled by another request; the site answers 503 so SePay sends it again later |
| **Money out** | A transfer leaving the account, ignored |
| **Other account** | Money arrived at an account other than the one you set up |
| **No matching payment** | The transfer content has no code of any payment, or has codes of two different payments (the site does not guess which) |
| **Payment cancelled** | Money arrived for a cancelled payment: check it and refund by hand if needed |
| **Invalid** | The transfer has no transaction ID or an amount not above 0 |
| **Wrong key** | The key in SePay (API Key) is wrong |
| **Wrong signature key** | The signature key in SePay is wrong |
| **Server clock off** | Your server time differs from SePay by more than 300 seconds |

## How the site matches a code

The site looks for a code made of a prefix plus a number (for example `ABCD123`) in both the code field and the transfer content. A bank can add text before or after it, change it to lowercase or add spaces, and it still matches. The site tries every prefix of 2 to 5 letters, so changing the **Code prefix** in Settings keeps older payments matching. Only a code that really exists on the site matches.

If the customer edits or deletes the transfer content, the transfer shows "No matching payment": open the right payment and use **Mark as paid**.

## Next step

Open a matched payment in [Manage payments](ban-hang-thanh-toan). For wrong-key or clock errors, fix them in [Connect SePay](ban-hang-ket-noi-sepay). To change the code prefix, see [Sales settings](ban-hang-cai-dat).
