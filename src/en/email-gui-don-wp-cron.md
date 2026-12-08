---
title: Email in bursts and WP-Cron scheduling
nav_title: Email bursts, WP-Cron
description: One person gets three emails at once, or reminders arrive late or together. Why WP-Cron piles up jobs on quiet sites and how to switch to a real cron.
---

WordPress has no timer of its own: scheduled jobs (WP-Cron) run only when someone opens a page on the site. On a quiet site, due jobs pile up and then run together on the next visit. For email this causes two faults: mail arrives late, and several emails arrive at once.

## Which Blueky jobs use WP-Cron

| Addon | Scheduled job | Interval |
|---|---|---|
| Blueky Support | Auto-complete tickets the customer left unanswered past the set days (see [Ticket rules](ho-tro-khach-hang-quy-tac-phieu)) | Hourly |
| Blueky Lite | Check subscription due dates, create the next period's payment, send renewal mail (see [Manage subscriptions](ban-hang-thue-bao)) | Every 15 minutes |

If cron runs late, the mail that goes with them (auto-completed ticket, renewal reminder) is late too.

## Switch to a real cron

1. In `wp-config.php`, add `define( 'DISABLE_WP_CRON', true );` so WordPress stops running cron on visits.
2. On the server or hosting, create a cron job that calls the site's `wp-cron.php` every minute (or every 5 minutes if the hosting limits it).
3. A few minutes later, check that scheduled jobs run on time: due subscriptions are updated and unanswered tickets complete themselves.

## One person gets three emails at once

For FunnelKit abandoned-cart email, two causes are common:

- Steps in the automation have a wait of zero or too short: set a wait between the emails (for example 1 hour, 1 day, 3 days).
- Several abandoned-cart automations are on, each sending its own email: keep only **one**.

Cron running in a burst, as above, also makes mail that came due over several hours go out in one pass.

## Next steps

If mail goes to strange addresses, see [Stop spam abandoned-cart emails from bots](email-chan-spam-gio-bo-do). If mail does not arrive or lands in spam, see [Email not reaching customers or landing in spam](email-khong-toi-khach).
