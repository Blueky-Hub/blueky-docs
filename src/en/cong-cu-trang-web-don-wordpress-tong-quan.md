---
title: WordPress clean-up: switches and how they work
nav_title: Clean-up switches
description: WordPress clean-up is the Blueky settings page of safe and quieter-admin switches; learn how to open and save it and how it defers to ASE and FluentAuth.
---

**WordPress clean-up** is a module of the Blueky plugin: one settings page with seven boxes of switches. Each switch turns on a clean-up or a convenience for WordPress, such as turning off comments, duplicating a page or sending a preview link. It replaces the matching features of the Admin and Site Enhancements (ASE) plugin, so you do not need a separate plugin for each job.

## Open and save the settings

::: steps
@step Open the page
Go to **Settings → Advanced → WordPress clean-up**.

@step Turn switches on or off
Each switch is a round chip with a check mark. Hover the **?** next to it for the full description. A switch with an extra field (revisions, days, footer text) has it right beside it.

@step Click Save
At the bottom, click **Save**. The page shows **Saved.** and changes take effect right away.
:::

Only administrators (the `manage_options` capability) can save this page.

## The seven boxes

| Box | Switches | Guide |
|---|---|---|
| **Safe defaults** | No comments · Limit revisions | [Safe defaults and a quieter admin](cong-cu-trang-web-an-toan-quan-tri) |
| **Quieter admin** | Slim top bar · Hide Help tab · Clear dashboard | [Safe defaults and a quieter admin](cong-cu-trang-web-an-toan-quan-tri) |
| **Users list** | Last login column · Registered column | [Safe defaults and a quieter admin](cong-cu-trang-web-an-toan-quan-tri) |
| **Brand in admin** | Branded login page · Logo in top bar · Admin footer text | [Brand in the WordPress admin](cong-cu-trang-web-thuong-hieu-quan-tri) |
| **Content tools** | Replace file in Library · Duplicate pages and posts | [Duplicate pages, posts and replace files](cong-cu-trang-web-cong-cu-noi-dung) |
| **Publishing** | Draft preview links · Publish missed schedules | [Draft preview links and missed schedules](cong-cu-trang-web-xuat-ban) |
| **Outside links** | Open in a new tab · Add nofollow · Menu items in a new tab | [Outside links](cong-cu-trang-web-link-ra-ngoai) |

## Defaults before you change anything

On a site without ASE every switch is off, except **Draft preview links** and **Add nofollow**, which are on (nofollow only has an effect while **Open in a new tab** is on). If the site used ASE, the first time you open the Blueky admin it copies the values ASE was using, so those jobs keep running after you turn ASE off.

## When ASE or FluentAuth already does the job

Two plugins must not do the same job twice, so Blueky steps aside:

- For any item ASE still runs, the switch shows **ASE is handling this** and a **Turn off in ASE** link. Turn the item off in ASE and Blueky takes over.
- **Branded login page** stays idle while the FluentAuth login customizer is on. It shows **FluentAuth is handling this** and a **Turn off in FluentAuth** link.

## Control it with AI over MCP

Two MCP abilities read and change these switches: `get-wp-tidy-settings` (read, plus the list of items ASE still runs) and `update-wp-tidy-settings` (turn switches on or off, set revisions to keep from 1 to 100; only the fields you send change). Both need an administrator. Connecting AI is covered in [Install](cai-dat).

## Next steps

Pick the box you need from the table, or go back to the [Overview of Blueky site tools](cong-cu-trang-web-tong-quan).
