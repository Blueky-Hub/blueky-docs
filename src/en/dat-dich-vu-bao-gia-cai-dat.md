---
title: Quote and invoice settings: tax, deposit, numbering
nav_title: Quote settings
description: Set defaults for tax, deposit, validity days, number prefixes, seller details, footer and the tour reminder email for new quotes and invoices.
---

The **Settings** tab of the Quotes screen holds the values every new document takes as its default. You set them once; each document can still be edited on its own.

## Open the tab

Go to the **Quote** screen and click the **Settings** tab. See [Quotes and invoices: the list](dat-dich-vu-bao-gia-danh-sach) if you do not know this screen yet.

## How to use it

::: steps
@step Set the defaults
Tax, deposit, how long quotes stay valid and when invoices are due.

@step Choose the numbering
Set the prefix for quote and invoice numbers.

@step Fill in your details
Company name, address, tax ID; add bank details in the footer.

@step Turn on alerts
Get emails when a customer accepts or pays, and before tour dates.

@step Save settings
New documents use these values; each one can still be changed.
:::

## The groups of settings

### Defaults for new documents

| Field | Default | Meaning |
|---|---|---|
| **Tax** | 0 | Tax percentage, for example 8 or 10 for VAT; 0 means no tax line. |
| **Deposit** | 30 | Percentage of payment 1. Above 0, new documents use two payments. |
| **Quotes valid for** | 7 days | A new quote's **Valid until** date is this many days out. |
| **Invoices due in** | 3 days | A new invoice's payment due date is this many days out. |

### Numbering

| Field | Default | Meaning |
|---|---|---|
| **Quote prefix** | `Q-` (`BG-` in Vietnamese) | Up to 12 characters. Under the field a **Next:** line shows the number to be issued, for example `Q-0001`. |
| **Invoice prefix** | `INV-` (`HD-` in Vietnamese) | Same as above. |

### On the document

| Field | Meaning |
|---|---|
| **Seller details** | Top of every document: company name, address, tax ID, phone. Defaults to the site name, the WooCommerce store address and email. |
| **Document footer** | For example bank transfer details, terms. |

### Notifications

| Field | Default | Meaning |
|---|---|---|
| **Tour reminder** | 3 days before | Every morning, invoices with a tour date this close are emailed to the site admin email. 0 means off, at most 60. |
| **Accept & payment alerts** | On | Emails the site admin email when a customer accepts or pays. |

The reminder email gathers invoices with a tour date in the coming days into one message, once a day at 8:00 on WordPress's background schedule; an invoice already reminded for a tour date is reminded again if you change the date.

::: note The site time zone
If the site time zone is not a city yet (for example it is "UTC+7"), the tab shows a warning that new documents use the addon's default time zone. Each document can still pick another zone. To change the default, set the city where your tours run under **Settings → General → Timezone** in WordPress.
:::

Click **Save settings** to apply. See also [Writing quotes and invoices](dat-dich-vu-bao-gia-soan) and [Emails sent](dat-dich-vu-email).
