---
title: Connect SePay to receive money
nav_title: Connect SePay
description: Connect SePay with one button or fill in the bank, account number and webhook by hand, choose the receiving account and turn on QR transfers for your site.
---

For the site to confirm payments by itself it must be linked to SePay: SePay tells your site whenever money arrives in your bank account. This part is in the **Settings** tab (Blueky → Sales → Payments), in the **SePay** card, which shows **On** or **Off**.

## How to use it

::: steps
@step Connect SePay
Press **Connect SePay**, or fill in **Bank**, **Account number** and **Account holder** by hand.

@step Choose the account
After connecting, choose the bank account that receives money in **Receive to**.

@step Turn on QR transfers
Tick **Enable** (**Take QR bank transfers**) so customers see a QR code when paying.

@step Try it safely
**Test mode** takes no real money. Turn it off before real customers.

@step Emails, then Save
Choose the customer emails and who gets told when money arrives, then press **Save**.
:::

## Option 1: quick connect

The **Connect SePay** button takes you to SePay to sign in and allow access. When you return, the site picks up the bank, account number and holder and creates the webhook, so you never copy a URL or a key.

The button appears only when the site has a Blueky License Key and the Blueky server is ready for quick connect. If it is not shown, use option 2.

Once connected, the SePay card shows:

- **Account**: the **Connected** label and your SePay sign-in, with a **Disconnect** button (the webhook already created keeps working).
- **Receive to**: choose the bank account and press **Save**. The site fills in the bank, account number and holder, creates (or updates) a "Money in" webhook secured with HMAC-SHA256 and, if your code prefix is 2 or 3 letters long, tries to add the prefix to SePay's payment code structure (this step is optional).
- **Webhook**: "Created on SePay", with a **New key** button.

If SePay has no bank account yet, the site says it is connected but no account is linked: link your bank at my.sepay.vn and choose again.

## Option 2: fill it in by hand

Fill in these fields, then **Save**:

| Field | What to enter |
|---|---|
| **Bank** | The bank that receives the money |
| **Account number** | The account linked to SePay, or its virtual account (VA) |
| **Account holder** | The holder's name, for example NGUYEN VAN A |
| **Webhook** | Your site's webhook address (read-only), pasted into my.sepay.vn → Webhooks |
| **Secret key** | The webhook security key, with a **New key** button |
| **Enable** | Tick **Take QR bank transfers** |

The **Manual setup** section at the bottom lists 5 steps on SePay:

::: steps
@step Create an account
At my.sepay.vn: create an account and link your bank.

@step Add the prefix
Company settings → Payment code structure: add your site's code prefix.

@step Add the webhook
Webhooks → Add: event "Money in", JSON, the Webhook URL above, security HMAC-SHA256 with the secret key, retry on error.

@step Fill in and save
Fill in the bank, account and holder on the site, tick **Enable**, then **Save**.

@step Send a test
Press "Send test" in SePay: a new row in **Bank transfers** means you are connected.
:::

## The secret key

The webhook is checked with HMAC-SHA256 (a signature with a timestamp, rejected when more than 300 seconds off) or with an API Key, using the same key for both. **New key** makes the old key stop working right away. After a quick connect the new key is sent to SePay for you; if you set it up by hand, you must update the key in my.sepay.vn → Webhooks, otherwise payments will not be confirmed.

## When something goes wrong

| Result in the Bank transfers tab | What to do |
|---|---|
| **Wrong key** or **Wrong signature key** | The key in SePay is wrong: copy the secret key again |
| **Server clock off** | The site server time is wrong: correct the server clock |

When quick connect fails, the site tells you why: the License Key is not accepted, belongs to another site or does not include Blueky Lite, access to SePay was not granted, the SePay session expired, or the SePay account lacks permission (it needs the company administrator role).

## Next step

Check the connection in [Check bank transfers](ban-hang-giao-dich). Adjust test mode, the code prefix and emails in [Sales settings](ban-hang-cai-dat). Then [create your first payment request](ban-hang-tao-yeu-cau).
