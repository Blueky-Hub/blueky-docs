---
title: The customer's quote page: view, accept and pay
nav_title: Customer page
description: See what customers see when they open a quote or invoice link, how they accept a quote with their name, pay a deposit or in full, and manage a subscription.
---

Each document has a page of its own for the customer at an address like `/?bk_quote=…` with a secret 32-character code. The customer needs no account: opening the link lets them view the document, accept a quote and pay. The page is not indexed by search engines.

## Where to get the customer link

In the [document editor](dat-dich-vu-bao-gia-soan), the **Customer link** block has a link box, a **Copy** button and an **Open customer view** button. Send the link by email (**Save & email customer**) or send it yourself by Zalo or WhatsApp, then click **Mark as sent**. A draft can only be opened by staff: for a customer the link of a draft says **Not available**.

## What the customer sees

| Part | Content |
|---|---|
| Top of the page | Number, kind, **Date**, **Valid until** (quote) or **Due** (invoice), **Prepared for** the customer's name |
| **Tour** | Tour date, start time with time zone, guests, pick-up |
| Lines table | **Product / service**, **Qty**, **Unit price**, **Disc.**, **Amount** |
| Totals | **Subtotal**, **Discount**, tax, **Total**, **Paid**, **Balance due** |
| **Payment schedule** | Payment 1 (deposit) and payment 2 (balance), each with a due date and **Paid** or **Unpaid** |
| **Recurring payment** | First period, each next period, number of periods and next due date |
| **Notes** | The notes you wrote for the customer |

A **Print / Save as PDF** button lets the customer print or save the document. If the document has a start time, the page states which time zone every time uses and says to go by that local time on tour day.

## Accepting a quote

A sent quote that is still valid shows an **Accept this quote** block: the customer types their full name and ticks **I accept this quote, total …**, then clicks **Accept quote**. If the box is not ticked, the page reminds them to **Tick the box to confirm you accept this quote**. After accepting:

- The document becomes **Accepted**, and the name of the person who accepted and the time are written in **History**.
- You get an email, if **Accept & payment alerts** is on in [Quote and invoice settings](dat-dich-vu-bao-gia-cai-dat).
- The customer sees **Thank you! Your acceptance has been recorded.**

## Paying

While the document has an amount left to pay, the page has a **Pay online** button:

| Button | When |
|---|---|
| **Pay deposit (payment 1)** with the amount | Two-payment document, deposit not yet paid |
| **Pay in full** | Two-payment document: pays both payments at once |
| **Pay balance (payment 2)** | Deposit already paid |
| **Pay** with the amount | Pay-once document |
| **Pay first period** with the amount | Recurring document |

A quote must be accepted before it can be paid; an invoice can be paid right after it is sent. With WooCommerce the customer pays through a WooCommerce order; without it, through a Blueky Lite QR page. See [How payment works and what it needs](dat-dich-vu-thanh-toan). For a recurring document, once the first period is paid there is a **Your subscription** block with a **Manage subscription** button to stop renewal.

## Messages on the page

- **This link is not valid or the document is not ready yet. Contact us for help.** A wrong link, or a document that is still a draft.
- **This quote has expired, so it can no longer be accepted.** The quote is past its **Valid until** date.
- **This document was cancelled.**
- **This quote became invoice …** with a **View invoice** button.
- **Paid in full. Thank you!**

When you are viewing as staff, the page says **You are viewing as staff** and does not count the customer view; a draft shows **Preview**.

Next, set defaults for documents in [Quote and invoice settings](dat-dich-vu-bao-gia-cai-dat).
