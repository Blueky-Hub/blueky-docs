---
title: Gamify and levels that unlock features
nav_title: Unlockable levels
description: Set the level members need to post, send direct messages or open a free course, plus the unlock box and the rank on the Leaderboard.
---

The **Level rules** tab of the **Gamify** page decides which level members need to post, send direct messages or take a course for free, and what the unlock box says when they do not have enough points yet. Levels come from the FluentCommunity Pro Leaderboard.

Open it at **Blueky › Community › Gamify**. This page only sets the content; turn on the blocks that use it in [Experience](cong-dong-trai-nghiem), tab **Visitors and paid courses**, cluster **Welcome and levels**.

## How to use it

::: steps
@step Check that levels exist
If the page says "No levels yet", the Pro version of the portal is not active on the site, or Leaderboard is off in the portal settings. Turn it on and reload. You can still type `level_N` (for example `level_7`).

@step Set the posting and messaging levels
In **Posting by level** choose **Post from level**; in **Messages by level** choose **Direct messages from level**. The choice **No limit** means no level is set.

@step Write the prompts
Fill in **Tip to level up**, **Button in post box**, **Tip for messages** and **How points work** (one sentence, for example "Each like you get is 1 point").

@step Declare locked courses
In **Locked courses**, write one line per course as `course slug | free level | price`, for example `course-a | level_7 | 9.999.000`. Leave the level empty if the course is sale-only, and the price empty if it is not for sale. A course that already has a line in **Course products** takes its price from the product, not from this field.

@step Link a course to a Blueky Lite product (optional)
In **Course products**, write one line per course as `course slug | Blueky Lite product ID | entry`, for example `course-a | 123 | mua`. The entry is `mua` (the product must be on sale), `ung-tuyen` (the product is not on sale and the button points to the application page set in **Lock screen**), `level_N` (free from level N) or `mien-phi` (not locked). Price, billing period and one-time fee come from the product. If hand-typed text elsewhere differs from the product, the page shows a red "Typed text differs from the product" warning: fix it in the product.

@step Save
Click **Save**.
:::

## Sections of the Level rules tab

| Section | Fields | Used by |
|:---|:---|:---|
| Posting by level | Post from level, Main posting space, Tip to level up, Button in post box | The **Posting by level** block |
| Messages by level | Direct messages from level, Tip for messages | The **Messages by level** block |
| Unlock box | How points work, Paid course category | The **Unlock box** block |
| Locked courses | Locked courses | Unlock box, Paid courses, Welcome, Roadmap |

**Main posting space** takes a space slug: anyone who has already posted there counts as unlocked. A course whose category contains the word in **Paid course category** (for example Pro) gets a lock on its own.

::: caution Real permissions stay in FluentCommunity
A level here only makes a prompt appear instead of an empty compose box. Real posting permission still lives in the space settings of the portal; messaging uses the same points in Portal settings › Messages.
:::

## The three blocks members see

- **Posting by level**: below the level, clicking **Post** shows a box "Post unlocks at Level N" with the points still missing.
- **Messages by level**: below the level, messaging someone you have never talked to shows an unlock box.
- **Unlock box**: the Unlock line on the Leaderboard becomes a link, locked courses show a lock and a price, and a box says how many points are left.

## Readable leaderboard and your rank

Turn on **Readable leaderboard** (cluster **Welcome and levels**) to hide people with 0 points, highlight your row and show **Your rank** with the points missing to enter the top 10. Rank follows all-time points: more points sit higher, equal points share a rank. Site admins, community admins and View as accounts have no name on the board, so they get no rank. The **How to earn points** field in Experience is the link shown under Your rank.

## Next steps

Guide newcomers through [Welcome and the onboarding course](cong-dong-chao-mung) and the [Roadmap page](cong-dong-lo-trinh), then check it with [Journey](cong-dong-hanh-trinh).
