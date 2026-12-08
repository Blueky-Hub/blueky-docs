---
title: Subscription plans that open spaces and courses
nav_title: Subscription plans
description: Attach spaces or courses to a Blueky Lite subscription plan so paying customers join the community on their own and leave when it pauses or ends.
---

When a Blueky Lite subscription plan has spaces or courses attached, a paying customer becomes a member of them automatically, and leaves when the subscription loses its rights. You never add or remove people one by one.

## Before you start

::: note Requirements
You need Blueky Lite 0.1.7 or later and FluentCommunity. Subscription plans live in the **Subscriptions** tab of Blueky Lite, section **Plans**; to create a plan see the [Sales overview](ban-hang-tong-quan).
:::

## How to use it

::: steps
@step Open the Plan form
In Blueky Lite, tab **Subscriptions**, open the form of the plan you want (new or existing).

@step Choose spaces and courses
In the **Opens spaces / courses** row, tick spaces and courses (courses carry a "course" note). A plan with spaces always gives the customer an account, if they do not have one yet.

@step Choose a lifetime tag (optional)
If you already have [Member tags](cong-dong-the-thanh-vien), the **Opens for life** row lets you pick a tag. When the money arrives the customer gets this tag and keeps it after the subscription ends; the tag decides what stays open.

@step Save the plan
Save the plan as usual. In the plan list, the plan's access line shows **Community:** followed by the space names.
:::

## When a customer gets in and out

| Subscription state | Result |
|:---|:---|
| Trial, active, overdue within the grace period, renewal cancelled but period not yet over | The customer is added to each space (a student in courses) |
| Paused, ended | The customer is removed |

Every add or remove is written to the subscription log ("Added to …", "Removed from …").

::: caution Safe removal rules
Only spaces the subscription itself added are removed, and nobody is removed while another subscription of theirs still opens the same space. A customer who joined a space earlier on their own is left alone. The list of spaces is copied into the subscription when it is granted: editing the plan later applies from the next renewal.
:::

## Next steps

Open spaces another way with [Member tags](cong-dong-the-thanh-vien), or sell single courses in [Paid courses](cong-dong-khoa-tra-phi).
