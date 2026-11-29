---
title: Draft preview links and missed schedules
nav_title: Draft preview links
description: Send a preview link so people without an account can review a draft, set when it expires, and let Blueky publish scheduled posts WP-Cron missed.
---

The **Publishing** box of [WordPress clean-up](cong-cu-trang-web-don-wordpress-tong-quan) has two switches: **Draft preview links** lets a client view an unpublished page without an account, and **Publish missed schedules** keeps scheduled posts from getting stuck when WP-Cron skips a run.

## Draft preview links

A preview link is a URL with a random key. Anyone who has it can view a page or post that is a draft, pending or scheduled, without logging in, which is handy to send to a client or to test on a phone. This switch is **on by default**.

::: steps
@step Set how long links last
In the **Publishing** box, enter **Days until the link expires** (1 to 365, default 30) next to the switch and click **Save**.

@step Copy the link
In the Blueky Pages or Posts tree, click **Copy public preview link** on the unpublished item. The link is created the first time, then **Public preview link copied** appears. If your browser blocks the clipboard, a box opens so you can copy it by hand.

@step Send it
The person opens the link and sees the page as if it were published, with no login.

@step Turn it off when done
Each item has its own **Turn off link** button in the Publishing process; the old link stops working right away.
:::

Good to know:

- Links work only for **draft, pending or scheduled** items of content types that are viewable on the site. Private items are never opened publicly.
- After the days you set, the link shows "This preview link has expired. Ask the site owner for a new one." Copy the link again to get a new one.
- When the item is published, made private or trashed, the old link stops working.
- The preview page is noindex, not cached, has comments closed and does not leak the key when a visitor clicks an outside link.

## Publish missed schedules

Sometimes WP-Cron misses and a scheduled post stays scheduled after its time. With **Publish missed schedules** on, Blueky checks every 15 minutes and publishes posts whose time has passed (up to 20 per run). It runs when someone visits the site, the same way WP-Cron does.

## Next steps

Need a draft to test with? [Duplicate pages and posts](cong-cu-trang-web-cong-cu-noi-dung) makes one fast. To check what visitors see after publishing, use [View as](cong-cu-trang-web-xem-nhu).
