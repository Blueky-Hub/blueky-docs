---
title: View as a member or a visitor
nav_title: View as member
description: Administrators see the community portal exactly as a member (choosing level, tags and spaces) or a logged-out visitor sees it, without logging out.
---

**View as** lets administrators see the community portal exactly as other people see it, without logging out. Only administrators can use it. In wp-admin you are still an administrator.

## How to use it

::: steps
@step Enter View as
In the portal, click the Blueky logo at the bottom of the sidebar and choose **Member** (**Pick level and tags**) or **Visitor** (**Not logged in**). Outside the portal, use the **View as** item on the WordPress admin bar, with **Member** and **Visitor (logged out)**.

@step Pick role, level and tags
The **Viewing as** bar floats at the bottom of the screen with **Member** and **Visitor** buttons. As a Member, pick a **Level**, then open **Unlock** to tick tags, spaces and courses. Click **Apply**.

@step Start over when needed
The **Start over** button puts the preview account back to its default level and tags (with a confirmation), and shows a result such as "Back to default: … spaces, … courses, … points, … posts".

@step Exit
Click the close button on the bar, or **Exit View as** in the reminder in wp-admin, or **Back to admin** in the popup to return to the Blueky Dashboard.
:::

## Two modes

| Mode | What you see |
|:---|:---|
| Member | The portal runs as a "preview account" the addon creates, one per administrator |
| Visitor | Every page outside wp-admin runs as if you were logged out |

The preview account has the subscriber role, cannot log in, and is hidden from the directory, member lists, @ suggestions, the leaderboard and the numbers. Its level is set by pinning its points to the minimum points of that level; tags are real tags added to this account; spaces from tags are added directly with no notification. The addon never changes data of real members and never sends mail to the preview account's address.

## Safety limits

- The mode expires after 8 hours, or leaves on its own after 30 minutes without activity.
- wp-admin, `admin-post.php` and every AJAX or REST call made from an open wp-admin page still run as the administrator.
- Pages in this mode are never cached.
- If another tab started View as, this tab shows the label "Another tab started View as".

::: tip Notes on the page
The **Journey** page has a **Notes** tab to read notes left while viewing as. See [Journey](cong-dong-hanh-trinh).
:::

## Next steps

Use View as to check [Member tags](cong-dong-the-thanh-vien) and [Gamify and levels](cong-dong-cap-do).
