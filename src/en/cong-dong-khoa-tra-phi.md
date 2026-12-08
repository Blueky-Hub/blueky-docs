---
title: Sell paid courses with Buy now and QR
nav_title: Sell courses
description: Sell courses with a VietQR code through Blueky Lite, set the lock screen, course spaces and Upgrade button; once paid, learners join automatically.
---

With **Paid courses**, a member clicks **Buy now**, scans a VietQR code, and when the full amount arrives they join the course and practice space on their own, with no click from you. Blueky Lite takes the payment; this page covers the display and the selling rules inside the community.

## Before you start

::: note Requirements
You need Blueky Lite (payments arrive through SePay) and a course already in FluentCommunity. Payment recording and each payment's history live in the Sales group, see [Sales overview](ban-hang-tong-quan).
:::

## How to use it

::: steps
@step Turn on two blocks
Go to **Blueky › Community › Experience**, tab **Visitors and paid courses**, cluster **Paid courses**, and switch on **Buy now (Blueky Lite)** and **Paid courses**. Under **Upgrade button** fill in **Upgrade button text**, **Upgrade button link** (empty: no button) and **Spaces with Upgrade** (free space slugs, separated by commas).

@step Declare the courses sold by QR
In **Gamify**, tab **Paid courses**, section **Sell with QR**, field **Sell with QR (Blueky Lite)**: one line per course as `course slug | price | term | practice space ID | FluentCRM tag slug | benefit; benefit | refund policy`. In the same section, tick **Gmail only** if people without an account must buy with Gmail so they can sign in with the Google button.

@step Build the lock screen
Field **Course lock screen**: one line per course as `course slug | promise | result; result | host | button | note under button | preview`. The button is `qr` or `Text > link`; the preview is `hop` or a link. The price comes from Sell with QR or Locked courses.

@step Link spaces to courses
**Course spaces**: one line per space as `space slug | course slug`; people not yet in the space see a card that leads to the course. **Inside the space**: one benefit per line, `{dan}` is the host's name.

@step Tune the Upgrade box and save
**Upgrade box title** (default "Upgrade in {community name}") and **Upgrade box subtitle** show when someone clicks the Upgrade button. Click **Save**.
:::

## The buying flow

- A member buys for themselves. A visitor who is not logged in enters a name and email.
- One email has only one pending payment per course; clicking again reopens the old one. A visitor can create at most 5 codes per hour per IP address.
- When the full amount arrives, the addon finds the account by email (creating it if missing), adds it to the course and practice space, and sets the FluentCRM tag. Every step is written to the payment history in Blueky Lite.
- Administrators can test the whole flow with a 2,000 ₫ payment.
- A price of zero or less never unlocks a course; unlocking needs the full current price paid.
- A subscription expiring does not remove students from the space of a course they bought.

The lock screen shows the price and a button, a **free preview** in place, the course space card, and a line "Or open it for free at Level N" if you set a level in [Gamify and levels](cong-dong-cap-do).

## Next steps

To grant access by subscription see [Subscription plans that open spaces](cong-dong-goi-thue-bao); to open spaces for a group of people use [Member tags](cong-dong-the-thanh-vien).
