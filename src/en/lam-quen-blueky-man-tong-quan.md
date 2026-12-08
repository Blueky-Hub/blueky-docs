---
title: The Blueky Dashboard: to-do items and quick numbers
nav_title: Dashboard
slug: blueky-one-dashboard
description: The Dashboard is the first Blueky page: what is still missing, your addon, module and update counts, the AI connection and the plugins running on your site.
---

The **Dashboard** is the summary page of Blueky. It is no longer on the sidebar (clicking **Blueky** in the WordPress menu opens the **Posts** list); you open it with the address `/wp-admin/admin.php?page=blueky&view=overview`. It tells you what your site still lacks, which Blueky plugins run on it at which version, and whether an update is waiting.

## How to use it

::: steps
@step Clear the to-do list
If a **To do** box is shown, each row is something your site still lacks, with a button to do it right away. Once done, the row disappears; when nothing is left, the whole box is hidden.

@step Finish the brand profile
While the **Brand Profile** is incomplete, its entry in **Settings** carries a **Not done** label. Click it to continue.

@step Check what runs here
The **On this site** table lists each Blueky plugin with its version and status. Click **Open** to go to that plugin's first screen.

@step Glance at the numbers
The cards below sum up what your site has; click a card to open its detail page.
:::

::: tip Quick links
Click the Blueky logo at the top of the sidebar to open your website or go back to WP Admin. See more in [The sidebar and the logo menu](lam-quen-blueky-thanh-ben).
:::

## The blocks on the Dashboard

The top line shows your site's domain, **Blueky Master** with its version number and the **WordPress** version.

| Block | What it tells you | Who sees it |
|---|---|---|
| **To do** | What is missing: **Add License Key** (a button of the same name) and **Connect AI to this site (MCP)** (the **Install & activate** button) | Superadmin |
| **Add-ons** card | How many addons are registered with Blueky | Superadmin |
| **Modules** card | How many modules are on out of all available modules | Superadmin |
| **Updates** card | How many are waiting to install, with the label **New** or **Up to date** | Superadmin |
| **Update server** card | Update status: **No License Key**, **Connected** or **Error** | Superadmin |
| **Connect an Agent (MCP)** | The MCP address and the **Agent config** to paste into Claude Desktop, Claude Code or Cursor; the label **Ready** or **MCP not ready** | Superadmin |
| **On this site** | A table of Plugin, Version, Status (**Up to date**, **Update available** or **From repo**); the **Add an add-on** button | Every administrator (the **Add an add-on** button is Superadmin only) |
| **At a glance** | Summary cards from the plugins that are on, each with an **Open →** link | Depends on each card's permission |
| **AI connection (MCP)** | The status of the two MCP plugins to install | Only shown while an MCP plugin is missing |

Every number card is a link: **Add-ons** and **Modules** open **Blueky Add-ons**, **Updates** opens the **Updates** page and **Update server** opens the **License Key** page.

::: note What Superadmin means
Superadmin is a Blueky-only permission above a regular administrator: it manages addons, modules, updates and the License Key. Other administrators can still open the Dashboard but do not see the blocks marked Superadmin.
:::

## Two buttons at the top of the page

- **Check for updates** (Superadmin only): asks the Blueky server right now instead of waiting, then opens the **Updates** page.
- **Changelog**: opens the changelog of every Blueky plugin.

## Connecting AI from the Dashboard

The **Connect an Agent (MCP)** box gives your site's MCP address and a ready-made config to paste into Claude Desktop, Claude Code or Cursor. The agent signs in with an **Application Password** of your account, not your real password. The steps are in [Connect Claude and AI agents to your site](cai-dat-he-thong-ket-noi-mcp).

## Next steps

Go on to [the Settings page](lam-quen-blueky-trang-cai-dat) for the tasks to do once, or see [the buttons on the top bar](lam-quen-blueky-thanh-tren).
