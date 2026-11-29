---
title: Writing quotes and invoices step by step
nav_title: Write a quote
description: Fill in the customer, tour, product lines, fees, tax and how they pay once, in two payments or recurring, then save, email and convert a quote to an invoice.
---

The document editor is where you build a complete quote or invoice. It has six input blocks on the left and a column of totals and actions on the right; the server always recalculates totals when you save.

## Open the editor

Click **New quote** or **New invoice** in the [document list](dat-dich-vu-bao-gia-danh-sach), or click the number of an existing document. The top of the screen has a link back to the list, the status label, **Created** date and the language of the document.

## How to use it

::: steps
@step Enter the customer
Name is required; add an email to send the document.

@step Add the tour
Optional: pick a tour, date and guests, then click **Add tour price to lines**.

@step Add lines and fees
Add any products or services, extra fees, discount and tax.

@step Set how they pay
Pay once, two payments with a deposit, or **Recurring** every period (Blueky Lite).

@step Save and send
Click **Save & email customer**, or copy the customer link and send it yourself.

@step Follow up
Convert an accepted quote to an invoice, or **Mark as paid**.
:::

::: tip Shared the link by Zalo or WhatsApp?
A draft is only visible to staff. Click **Mark as sent** so the customer can open it.
:::

## The input blocks

| Block | Content |
|---|---|
| **Customer** | **Full name** (required), **Email**, **Phone / WhatsApp**, **Address / hotel**, **Document language** (Vietnamese or English: the customer page, email and payment use it; line names and notes stay as typed) |
| **Tour** (optional) | **Tour**, **Tour date**, **Start time**, **Time zone**, **Type**, **Adults**, **Children**, **Pick-up**; the **Add tour price to lines** button takes the price from the tour price table |
| **Products & services** | A table of lines: **Product / service**, **Qty**, **Unit price**, **Disc. %**, **Amount**; **Add line** and **Add from a product…** |
| **Fees, discount & tax** | **Extra fees** (**Add fee**), **Discount on the whole document** (an amount), **Tax** (%, applied after discount and fees) |
| **Payment** | How they pay, and the due date of each payment |
| **Notes & validity** | **Valid until** (quote) or **Payment due** (invoice), **Notes for the customer**, **Internal note** (never shown to the customer) |

### The Tour block

Picking a tour fills the time list, tour type, maximum guests, child age note and pick-up list from that product's own booking setup. **Time zone** defaults to the site's; the start time on the document is read in this zone, and the customer page converts it to the customer's own time. On an invoice, **Start time** is required when there is a tour date. The **Add tour price to lines** button needs a tour product that has a price table; if there is none, the box says **No tour product has a price table yet**. After the tour price is added you can still edit it. Tours are added through this block, not through the ordinary product list.

### The Payment block

- **Pay once**: the customer pays the full amount.
- **Two payments**: **Payment 1 (deposit)** as a percentage or an **Amount**, with **Payment 1 due** and **Payment 2 due**. The customer pays payment 1 online, then payment 2 from the same link, or everything at once.
- **Recurring**: only shown when Blueky Lite is ready to bill by subscription. Choose **Every** (a number) and a unit of days, weeks, months or years; **Number of periods** (0 means until cancelled); **Starts** (empty means the day they pay). The first period is the whole document; later periods only include lines not ticked **First period only**. Before each period the customer gets an email with a QR payment link.

New documents take their defaults from [Quote and invoice settings](dat-dich-vu-bao-gia-cai-dat): tax, deposit, validity days or payment due days.

## The right-hand column

| Block | Content |
|---|---|
| **Summary** | **Subtotal**, **Discount**, **Fees**, **Tax**, **Total**, payment 1 and 2 (or **Each next period**), **Paid**, **Balance**. The **Create draft** or **Save** button, and **Save & email customer** |
| **Customer link** | A link box, a **Copy** button, an **Open customer view** button; a draft has a note and a **Mark as sent** button |
| **Actions** | **Convert to invoice**, **Mark as paid**, **Cancel document**, **Delete**, **Reopen as draft**; a note about the reminder email before the tour date |
| **Payment orders** | WooCommerce orders created to collect payment (with WooCommerce) |
| **Subscription**, **QR payments** | The subscription and QR payments in Blueky Lite (when present) |
| **History** | A log: created, sent, customer opened the link, accepted, payment received, reminder |

## Actions to handle with care

- **Save & email customer** needs the customer's email; without it you see **Add the customer email first.** If sending fails, the screen asks you to check the site's mail settings (SMTP).
- **Convert to invoice** creates a new draft invoice, copying customer, tour, lines, fees, tax, deposit and any amount already paid. The quote is kept and marked accepted.
- **Mark as paid** asks you to confirm and records no online payment.
- **Delete** moves the document to the trash and its pending payment orders can no longer be paid; **Cancel document** asks you to confirm, and a cancelled document can be reopened as a draft.

See what the customer sees in [The customer's quote page](dat-dich-vu-bao-gia-trang-khach).
