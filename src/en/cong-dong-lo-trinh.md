---
title: Roadmap page with the bkc_roadmap shortcode
nav_title: Roadmap page
description: Build a Roadmap page for members with stages, level rewards, next steps and companions using the bkc_roadmap shortcode and Gamify settings.
---

The **Roadmap** page shows members which stage they are on, what each level unlocks and what to do next. You write the content in the **Roadmap** tab of **Gamify**, then place the `[bkc_roadmap]` shortcode on a WordPress page. No block needs to be on in Experience.

## How to use it

::: steps
@step Create the page with the shortcode
Create a WordPress page and paste `[bkc_roadmap]`. The old `[hxn_lo_trinh]` shortcode still works.

@step Declare the page
Go to **Blueky › Community › Gamify**, tab **Roadmap**, section **Roadmap page**: fill in **Roadmap page** (the link of the page you made), **Title** (default "Your roadmap"), **Intro**, **Map footnote** and **Visitor invite** (for logged-out visitors viewing the page).

@step Write the stages
Section **Stages and rewards**, field **Stages**: one line per stage as `Name | what you get | opens when | level | course slug | link | small label`. The last stage is the Goal.

@step Level rewards and next steps
**What each level unlocks**: `level number | what it unlocks`. **Next step per stage**: `stage number | title | text | button text | link`.

@step Add companions
Section **Companions**: **Companions** (`username | display name`) and **Companions note** (one sentence under the list). Click **Save**.
:::

## What members see

The page shows **Your roadmap**, a map of N stages (N is the number of stages you wrote; shown as **Bản đồ N chặng**) with the next steps of the first stage, which include **Next level** (shown as **Lên cấp tiếp theo**) when you filled in **Final task** in the **Onboarding course** tab, and a card for companions (shown as **Cùng đi với bạn**). Stages tied to a level need the levels from FluentCommunity Pro, see [Gamify and levels](cong-dong-cap-do).

::: note Roadmap in lessons
The Roadmap strip at the top of onboarding course lessons belongs to [Welcome and the onboarding course](cong-dong-chao-mung) and needs no shortcode.
:::

## Next steps

Walk the page as a newcomer with [Journey](cong-dong-hanh-trinh), or place other shortcodes from [Number shortcodes](cong-dong-shortcode).
