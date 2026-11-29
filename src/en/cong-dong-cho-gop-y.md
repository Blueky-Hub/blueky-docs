---
title: Awaiting feedback, track posts that need a mentor
nav_title: Awaiting feedback
description: Label posts in submit-work and Q&A topics as Awaiting feedback so mentors see unanswered posts and mark them as resolved.
---

**Awaiting feedback** makes posts in certain topics behave like support tickets: a mentor sees which posts are waiting, which already got feedback and which are done. The addon only adds labels and buttons; it does not edit posts or comments and sends no notifications.

## How to use it

::: steps
@step Turn on the block
Go to **Blueky › Community › Experience**, tab **Feed and spaces**, and switch on **Awaiting feedback**. This block is for logged-in members only.

@step Declare the topics
In **Awaiting feedback topics**, write one line per topic as `topic slug | name`, for example `submit | Submit work` and `qa | Q&A`. Posts in these topics wait for a mentor.

@step Declare the mentors
Mentors are site administrators, community admins and moderators, the admins and moderators of that very space, and people with a badge listed in **Badges counted as admins** (see [Community numbers](cong-dong-so-lieu)).

@step Save and use it
Click **Save**. A mentor opens a post and clicks **Mark as resolved** when it is done.
:::

## The three states

| Label | When |
|:---|:---|
| Awaiting feedback | A new post; or the author replied after the latest feedback; or the author replied after the post was resolved (it reopens on its own) |
| Feedback given · waiting for edit | A mentor replied after the author last spoke |
| Resolved | A mentor clicked **Mark as resolved** |

Comments from other members do not change the state. Inside a space and on the Members page an **Awaiting feedback** chip filters the waiting posts (across every space the viewer can enter, for the last 30 days).

::: note Measuring handling time
The addon keeps the latest 500 marks to measure the time from waiting to resolved. State data is cached for 10 minutes but refreshes at once when a new post, comment or mark appears.
:::

## Next steps

Guide newcomers with [Welcome and the onboarding course](cong-dong-chao-mung), or review block settings in [Experience](cong-dong-trai-nghiem).
