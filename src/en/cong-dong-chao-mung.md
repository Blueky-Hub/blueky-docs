---
title: Welcome new members and the onboarding course
nav_title: Welcome new members
description: Build the multi-step Welcome card in the feed, the pinned post, the congratulation line and the Roadmap strip in onboarding lessons for new members.
---

The **Welcome** and **Onboarding course** tabs of the **Gamify** page write the content for the Welcome card in the feed and the Roadmap strip in the onboarding course. Open **Blueky › Community › Gamify**. Turn on the **Welcome steps** block in [Experience](cong-dong-trai-nghiem), tab **Visitors and paid courses**, cluster **Welcome and levels**.

## How to use it

::: steps
@step Write the steps
Tab **Welcome**, section **Welcome card in the feed**, field **Steps**: one line per step as `Name | description | button text | kind | link`. Kind is `video`, `post` or `link`; a `post` step is done once the member has commented on the pinned post.

@step Pick the pinned post and when to hide
Fill in **Pinned welcome post** (empty: the button that points to a post in the portal's Welcome banner) and **Hide from level** (a level number; 0 means never hide).

@step Write the hints on the pinned post
The **Pinned welcome post** section has **Hint on pinned post** (shown right above the comment box), **Sample greeting** and **Congratulations** (shown when a newcomer sends their first greeting).

@step Set up the onboarding course
Tab **Onboarding course**: fill in **Onboarding course slug**, **Intro lesson slug** and **Duplicate step to hide** (the bold step name in the intro lesson that the Welcome card already covers).

@step Declare the newcomer tasks
**Newcomer tasks**: one line per task as `Task name | lesson ID | lesson slug | note`; done when the member clicks Complete lesson. **Final task**: `Name | level | note | button text | link`, done when they reach that level. Click **Save**.
:::

## What members see

- A multi-step **Welcome** card in the feed, a hint on the pinned post and a congratulation box.
- The **Your roadmap** strip at the top of onboarding course lessons, with **Next level**.
- Visitors do not see the Welcome card (the block is for members only).

::: tip Avoid repeated tasks
Onboarding courses often have a "to do" lesson that repeats the Welcome steps. Put that task name in **Duplicate step to hide** so it does not show twice.
:::

## Next steps

Draw the stage map in the [Roadmap page](cong-dong-lo-trinh) and set unlock levels in [Gamify and levels](cong-dong-cap-do).
