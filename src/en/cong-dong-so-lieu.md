---
title: Community numbers and the online dot
nav_title: Community numbers
description: Show a Members, Online, Admins row in the About card and a green dot on the avatars of people who were in the community in the last minutes.
---

Two blocks make a community look alive: **Community numbers** (a Members · Online · Admins row) and **Online dot** (a green dot on avatars).

## How to use it

::: steps
@step Turn on Community numbers
Go to **Blueky › Community › Experience**, tab **Feed and spaces**, and switch on **Community numbers**.

@step Declare admin badges (optional)
In **Badges counted as admins**, enter badge slugs separated by commas, in display order (for example `group-leader, admin`). Leave it empty to count WordPress administrators. This field also decides who the mentors are in [Awaiting feedback](cong-dong-cho-gop-y).

@step Turn on the Online dot
On the **General** tab, cluster **Tidy screens**, click **Customize** and switch on **Online dot**. This block is for members only.

@step Save
Click **Save**.
:::

## Where the numbers show

The numbers row shows in the About card, the space card and the About page. Visitors who are not logged in only look; members who click it open the Members page with **Admins** and **Online now** filter chips.

| Number | How it is counted |
|:---|:---|
| Members | Active community profiles of accounts still on the site, leaving out View as accounts |
| Online | Of those, people who were in the community in the last 15 minutes |
| Admins | Of those, people with a badge listed in Badges counted as admins (empty: WordPress administrators) |

For one space, the number is the active members of that space and admins are the space's admins and moderators. A private space only returns numbers to its members and to administrators. Numbers are cached for 60 seconds.

## The online dot

The green dot sits on the avatar of anyone who was in during the last 15 minutes: in the feed, in comments and in the member directory.

::: note Your rank
The rank on the Leaderboard belongs to the **Readable leaderboard** block, see [Gamify and levels](cong-dong-cap-do).
:::

## Show numbers on a WordPress page

To put the numbers row on a page outside the portal, use the `[blueky_community_stats]` shortcode or the counting shortcodes in [Number shortcodes](cong-dong-shortcode).

## Next steps

Let mentors see posts that need feedback in [Awaiting feedback](cong-dong-cho-gop-y).
