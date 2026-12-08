---
title: Safe defaults and a quieter admin
nav_title: Safe defaults
description: Turn off comments, limit revisions, slim the top bar and dashboard, and add Last login and Registered columns to the Users list.
---

The first three boxes of [WordPress clean-up](cong-cu-trang-web-don-wordpress-tong-quan) make the admin quieter and keep less stray data: **Safe defaults**, **Quieter admin** and **Users list**. Switch on what you need, then click **Save** at the bottom.

## How to use it

::: steps
@step Open WordPress clean-up
Go to **Settings → Advanced → WordPress clean-up**.

@step Switch on what you need
Pick from the three boxes in the tables below. Enter the revision number in the small field next to **Limit revisions**.

@step Click Save
Changes apply on the next admin page you load.
:::

## Safe defaults

| Switch | What it does |
|---|---|
| **No comments** | Closes comments and pings on every content type, hides the Comments menu and the Discussion settings, blocks comment posting and sends the Comments screen back to the dashboard. Existing comments are kept, not deleted; turn the switch off to use them again. |
| **Limit revisions** | Keeps only the newest revisions of each page or post (field **Revisions to keep**, 1 to 100, default 10). Older ones are deleted when you save and cannot be restored. |

::: caution Old revisions cannot come back
A low number means you accept losing the edit history of long posts. Think before lowering it.
:::

## Quieter admin

| Switch | What it does |
|---|---|
| **Slim top bar** | Removes the WordPress logo, the site-name menu, Updates, Comments, New, the "Howdy" greeting (your name and Log out stay) and the SEOPress item. |
| **Hide Help tab** | Removes the Help tab at the top right of admin screens. |
| **Clear dashboard** | Removes Welcome, Quick Draft, Activity, At a Glance, WordPress News, Site Health and the SEOPress Analytics widget from the WordPress dashboard. |

## Users list

| Switch | What it does |
|---|---|
| **Last login column** | Adds a sortable **Last login** column to the Users list. Google sign-in through FluentAuth counts too. People who never logged in show a dash. Times ASE already recorded are copied over. |
| **Registered column** | Adds a sortable **Registered** column. |

Both columns show day/month/year and hour:minute.

## Good to know

- A switch may be handled by ASE; then it stays idle until you turn it off there (see [WordPress clean-up: switches](cong-cu-trang-web-don-wordpress-tong-quan)).
- **Last login** records times only from when the switch is on, so people who logged in earlier may have no time yet.

## Next steps

To put your own logo and colors on the login page and top bar, see [Brand in the WordPress admin](cong-cu-trang-web-thuong-hieu-quan-tri).
