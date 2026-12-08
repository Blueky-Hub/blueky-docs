---
title: Stop spam abandoned-cart emails from bots
nav_title: Stop abandoned-cart spam
description: Bots fill carts with junk emails and FunnelKit mails them abandoned-cart reminders. Block bots at checkout and set up FunnelKit so mail does not burst.
---

If your mail log is full of "abandoned cart" emails to strange addresses, mostly suppressed, a bot is adding items to the cart and typing junk emails at checkout. Blueky does not send this email: FunnelKit Automations does, so the fix is at checkout and in FunnelKit.

## Block bots at checkout

FunnelKit records a cart as soon as someone types an email, so blocking bots here works best.

1. Add a human check (for example Cloudflare Turnstile) or a hidden trap field to the checkout form.
2. Set a per-IP rate limit on the add-to-cart path (`?add-to-cart=`) and on checkout, in Cloudflare or on the server.

The limits built into Blueky Booking apply only to its own forms, not to the WooCommerce cart.

## Set up FunnelKit

Labels may differ by FunnelKit version; look for the matching option.

- Raise the wait before a cart counts as abandoned (for example 60 minutes).
- Turn on the option that needs the customer's consent before tracking the cart.
- Add conditions to the automation, such as a minimum cart value.
- Let each contact enter the automation once in a period.

## One person gets three emails at once

- Set a wait between the emails in the automation (for example 1 hour, 1 day, 3 days); a wait of zero sends them in a burst.
- Check that only **one** abandoned-cart automation is on.
- On a quiet site, scheduled jobs run in a burst: see [Email in bursts and WP-Cron scheduling](email-gui-don-wp-cron).

## Next steps

See the other email sources in [Email overview](email-tong-quan). Blueky's FunnelKit events and merge tags are in [Use AI and FunnelKit with Sales](ban-hang-ai-funnelkit).
