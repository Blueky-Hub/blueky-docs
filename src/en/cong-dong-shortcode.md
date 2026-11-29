---
title: Community and course number shortcodes
nav_title: Number shortcodes
description: A table of shortcodes that show member, post, course, student and progress numbers on a WordPress page, with a Copy button and a 5-minute cache.
---

Paste a shortcode into a page, post or widget to show live community numbers. The page **Blueky › Community › Shortcodes** lists them all, with a **Copy** button and a **Now** column showing the site-wide value. Numbers refresh every 5 minutes.

## How to use it

::: steps
@step Open the Shortcodes table
Go to **Blueky › Community › Shortcodes**. The table has three groups: **Community**, **Courses** and **Accounts**.

@step Copy a shortcode
Click **Copy** next to the shortcode you need; the button changes to **Copied**.

@step Paste it into a page
Paste it into a page, post or widget. The attributes `space="…"` and `course="…"` take a slug or an id; leave them out to count everything.
:::

## The shortcodes

| Shortcode | Shows |
|:---|:---|
| `[blueky_community_members]` | Active community members |
| `[blueky_community_online minutes="15"]` | Members active in the last N minutes (default 15, from 5 to 1440) |
| `[blueky_community_posts space="slug"]` | Published posts; add `space` for one space |
| `[blueky_community_comments]` | Published comments |
| `[blueky_community_spaces]` | Published spaces |
| `[blueky_community_space_members space="slug"]` | Members of one space (empty: all spaces) |
| `[blueky_community_courses]` | Published courses |
| `[blueky_community_sections course="slug"]` | Chapters |
| `[blueky_community_lessons course="slug"]` | Published lessons |
| `[blueky_community_students course="slug"]` | Enrolled students |
| `[blueky_community_completions course="slug"]` | Lessons completed by all students |
| `[blueky_community_my_progress course="slug"]` | Progress (%) of the person viewing, empty when not enrolled |
| `[count-subscribers]` | Users with the Subscriber role |
| `[count-admins]` | Users with the Administrator role |
| `[logged_in_subscriber_count]` | Subscribers with a valid login session |

The last three keep their old names so content you once added by hand in `functions.php` or Code Snippets keeps working; they only register when that name is not taken.

::: note Private spaces
The `space` and `course` attributes only accept public spaces or courses, unless the author of the post holding the shortcode is an administrator.
:::

## Other shortcodes of the addon

- `[blueky_community_stats]`: the **Members · Online · Admins** row, see [Community numbers](cong-dong-so-lieu).
- `[bkc_roadmap]`: the Roadmap page, see [Roadmap page](cong-dong-lo-trinh).
- `[bk_tag_content tag="…"]`: content by tag, see [Member tags](cong-dong-the-thanh-vien).

## Next steps

Pick the numbers to show, then check the page in [View as](cong-dong-xem-nhu) mode to make sure visitors see it right.
