---
title: Update Blueky and its addons safely
nav_title: Safe updates
description: Check for updates, update one Blueky plugin or all of them, learn how 12-hour auto-updates work and how Blueky restores a plugin after an interrupted update.
---

The **Updates** page lists every Blueky plugin (Blueky and its addons) with the version in use, and lets you update one or all of them. Updates are signed by the Blueky server, so they need your [License Key](cai-dat-he-thong-ma-ban-quyen): without one the top of the page shows an **Add your License Key to get updates** box.

## How to use it

Open **Settings → Advanced → Updates** (a number badge next to **Settings** on the sidebar is how many plugins are waiting).

::: steps
@step Check for updates
Click the blue **Check for updates** button at the top to ask the Blueky server right now instead of waiting.

@step Read what changed
Click **View changes** to open the [changelog](cai-dat-he-thong-thay-doi) and see what is new or fixed in each version.

@step Update
On a row with a new version click **Update to …**, or click **Update all (n)** when several plugins are waiting. While it runs the button reads "Updating… do not close" and the page shows an "Updating…" overlay with "Keep this page open. It reloads by itself when done.": wait until it finishes. After Update all the page says "All Blueky plugins are up to date."; after a single plugin it says "… updated to …".

@step Auto-update
Always on: new versions install by themselves. New versions show up, and auto-updates run, about every 12 hours.
:::

## Columns and statuses

The table has the columns **Plugin**, **Version** (with an arrow to the new version when there is one) and **Status**. Some plugins carry an **alpha** tag (the frame is still being built, may change a lot) or **beta** (tried on real sites); official versions have no tag. The **Settings** button (with a gear icon) on the row of an addon that has a settings page opens that page.

| Status | It means |
|---|---|
| **Up to date** | You run the latest version. |
| **Update available** | Click **Update to …**. |
| **Needs PHP … (site runs …)** | The new version needs a newer PHP; ask your host to upgrade, then update. |
| **Loaded from the repo (no auto update)** | A plugin loaded from a developer's source. |
| **Checking for updates…** | Blueky is fetching the information in the background. |

The secondary button **WordPress updates** opens the WordPress update page. If the site turns plugin auto-updates off (in wp-config.php or at the host), the page says so.

## If an update is interrupted

A Blueky plugin update keeps going when you close the tab or lose your connection. Before updating, Blueky records which plugins were active. If a plugin is left only in WordPress's temporary backup folder, the next time you open the admin Blueky moves it back, turns it on again and shows a notice: "Blueky restored a plugin interrupted during an update: …. The old version is running again. Click Update again and wait until it finishes."

::: caution Limit
Blueky cannot rescue the Blueky plugin itself if it is lost, because the restore code lives inside it. In that case install Blueky again by following [Install and activate Blueky](cai-dat).
:::

## Troubleshooting

- "No newer version for this License Key." The key does not cover that version; see [License Key](cai-dat-he-thong-ma-ban-quyen).
- "Couldn't update. Try again in a few minutes." Try again; if it repeats, [send a request](lam-quen-blueky-ho-tro).
- "You can't update plugins on this site." Use an Administrator account.
- "Blueky does not install an older version over the one in use." Blueky blocks downgrades.

## Next steps

::: cards 2
- [](cai-dat-he-thong-thay-doi) {file-text} — Read the changelog
- [](cai-dat-he-thong-addon) {puzzle} — Install more addons
:::
