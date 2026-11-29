---
title: Sales settings: test mode, emails, subscriptions
nav_title: General settings
description: The general Sales settings: test mode, code prefix, customer emails, who is told when money arrives, and the due, grace and end periods of subscriptions.
---

Besides the SePay card (see [Connect SePay](ban-hang-ket-noi-sepay)), the **Settings** tab (Blueky → Sales → Payments) has two more cards: **General** and **Subscriptions**. Press **Save** when you are done; the site says "Settings saved.".

## The General card

| Setting | What it does | Default |
|---|---|---|
| **Test mode** (**No real money**) | New payments are marked **Test** and take no real money. The payment page shows "Simulate paying" buttons instead of the QR code (only to logged-in administrators); bookings and emails run as if the money arrived | Off |
| **Code prefix** | 2 to 5 letters; the transfer content is the prefix plus a number. Applies to new payments only | New site: 4 random letters. A site that already has payments: BK |
| **Customer emails** (**Payment link and receipt**) | Whether the payment link and the receipt are emailed to customers | On |
| **Notify when paid** | Emails told when money arrives, separated by commas; empty means no email | The site's admin email |

::: caution Two sites, one bank account
If another site also receives money into the same bank account, give each site its own **Code prefix**. Otherwise a transfer for this site can match a payment with the same number on the other site.
:::

While **Test mode** is on, every Sales page starts with the notice **Test mode is on.** Remember to turn it off before real customers.

## The Subscriptions card

| Setting | What it does | Default |
|---|---|---|
| **Recurring payments** (**Subscriptions and plans**) | Turning it off only hides the screens: the Subscriptions tab and the Recurring type. Existing subscriptions keep renewing | On |
| **Bill before due** | Days before the end date to create the renewal payment and email it (0 to 30) | 3 days |
| **Grace period** | Days after the end date the customer keeps access while unpaid; after that it is suspended (0 to 60) | 3 days |
| **End if unpaid** | Days after the end date an unpaid subscription ends for good; also how long a first payment may wait (1 to 365) | 14 days |
| **Subscription emails** | **Sent by Blueky Lite** or **Sent by FunnelKit Automations**. Shown only when FunnelKit Automations is running | Sent by Blueky Lite |

**End if unpaid** cannot be smaller than **Grace period**: if you enter a smaller number, the site raises it to the grace days. How these numbers run is in [Manage subscriptions](ban-hang-thue-bao). If you let FunnelKit send the emails, see [AI and FunnelKit](ban-hang-ai-funnelkit).

## Next step

When the settings are done, try [Create a payment request](ban-hang-tao-yeu-cau) in test mode, then turn test mode off. See the emails these settings control in [What customers get](ban-hang-khach-nhan-gi).
