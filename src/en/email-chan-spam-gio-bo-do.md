---
title: Stop bot spam triggering abandoned-cart emails
nav_title: Stop bot cart spam
description: Bots fill carts with junk emails and Blueky Automations mails them cart reminders. How to block bots at checkout and fix the automation.
---

If your mail log is full of "abandoned cart" emails to addresses you do not know, and most are suppressed, a bot is adding items to the cart and typing junk emails at checkout. This email comes from the abandoned-cart automation in Blueky Automations, so the fix is at checkout and in those automations.

## Signs you are being spammed

- Many identical emails (the same subject) go to many different addresses in one day.
- The recipients look random, or sit on domains you never had customers from.
- In your mail provider's log, most messages show as suppressed: that address bounced or reported spam before. The provider no longer sends to it, but each attempt may still count against your mail quota.
- Abandoned carts in Blueky Automations jump, while real revenue and orders stay the same.
- One person gets three emails at once (see the last section).

## Why bots can do this

Blueky Automations usually records a cart as soon as someone types an email at checkout. If the cart does not become an order after a waiting time, it counts as abandoned and the automation runs. A bot does not need to buy: adding one product and typing any address is enough to trigger the automation for that address. Because the address is junk, the mail bounces, and your sending domain slowly loses reputation.

## Step 1: block bots at checkout

This is the most effective layer: if a bot cannot enter an email, Blueky Automations has nothing to record.

1. **Human check.** Add Cloudflare Turnstile (or an equivalent) to the checkout form, with a WooCommerce-compatible plugin or the service's own instructions.
2. **Hidden trap field.** Add a field real people cannot see; a bot that fills it is rejected.
3. **Per-IP rate limit.** In Cloudflare (or on the server), set a rule that limits how often one IP may call the add-to-cart path (`?add-to-cart=`) and checkout in a short window. Pick a threshold high enough that real customers are not blocked, then lower it if bots still get through.
4. **Block the source.** If most spam comes from a few IPs, countries or networks where you have no customers, block or challenge just those.

::: caution Do not block real payments
Do not put a challenge or limit on the payment gateway's return page or on webhook addresses, because the server calls them, not a person. After you turn a rule on, place a test order yourself.
:::

The limits built into Blueky Booking apply only to its own forms (restaurant tables, consultations, quotes), not to the WooCommerce cart. The table is in [Email overview](email-tong-quan).

## Step 2: set up Blueky Automations so bots do not trigger mail

Labels may differ slightly by version; look for the matching option.

| What to do | Effect |
|---|---|
| Raise the wait before a cart counts as abandoned (for example 60 minutes) | A just-created cart does not trigger mail at once, which cuts sends for carts a bot drops quickly |
| Turn on the option that needs the customer's consent before tracking the cart | Bots rarely consent, so they are not recorded |
| Add conditions to the automation (minimum cart value, exclude temporary email domains) | Junk carts do not enter the automation |
| Let each contact enter the automation once in a period | One address does not get the whole sequence again and again |

## Step 3: clean up after the spam

1. In Blueky Automations, delete or cancel the abandoned carts and contacts with unknown emails so the automation does not send the mail still queued.
2. Keep your mail provider's suppression list as it is. Do not remove entries to send again: those addresses bounced.
3. If your domain's reputation has dropped (real mail goes to spam), see [Email not reaching customers or landing in spam](email-khong-toi-khach).

## One person gets three emails at once

- Set a wait between the emails in the automation (for example 1 hour, 1 day, 3 days). A wait of zero sends the whole sequence in a burst.
- Check that only **one** abandoned-cart automation is on. Three different subjects reaching one person is often three separate automations.

## Check that it worked

Watch the mail log for a few days. A clear drop in strange emails, then in suppressed mail, and abandoned carts in Blueky Automations falling back near your real order count, show the block is working. If it is not, lower the rate-limit threshold from step 1.

## Next steps

See the other email sources in [Email overview](email-tong-quan). Blueky's events and merge tags for email automation are in [Use AI and email automation with Sales](ban-hang-ai-funnelkit).
