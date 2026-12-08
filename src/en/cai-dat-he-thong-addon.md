---
title: Install and manage addons (Add-on store)
nav_title: Add-on store
description: Install, activate and update Blueky addons from the Add-on store, see the addons and modules running on the Blueky Add-ons page, and read each status.
---

Addons are separate plugins that add features to Blueky; modules ship inside Blueky, so there is nothing to install. Two pages help you manage them: the **Add-on store** to install new ones and **Blueky Add-ons** to see what runs.

## Add-on store: install a new addon

Open **Settings**, click **Blueky Add-ons** at the bottom of the column, then pick **Add-on store** in the **Show** select (or click the **Add an add-on** button in the **On this site** table of the [Dashboard](lam-quen-blueky-man-tong-quan)). The store has no entry in the sidebar. Your License Key decides which addons you can install, so [enter the key first](cai-dat-he-thong-ma-ban-quyen); without one the top of the page shows an **Add your License Key to install add-ons** box.

::: steps
@step Browse the store
Each row names the addon, gives a short description and a status label. Click a row to see on the right what the addon does, what it needs and the button to install it.

@step Install in one click
Click **Install & activate**. Your License Key must include that addon.

@step Activate
The addon shows up right away in the **Installed** tab; its own screens open from **Add-ons → Other apps**. A "… is installed and active" notice confirms it.

@step Set it up
Its settings are under **Settings → Advanced** (the select at the top of the page).
:::

The addons in the store and their conditions:

| Addon | What it does | Condition |
|---|---|---|
| **Blueky Booking** | Online booking for tours, restaurant tables and appointments | Needs the WooCommerce plugin |
| **Blueky Docs** | Documentation pages with a table of contents and search | None |
| **Blueky Lite** | QR bank transfer payments without WooCommerce, confirmed automatically | Not for sites with WooCommerce |
| **Blueky Support** | A support ticket portal where customers open and follow tickets | Needs one of WooCommerce, FluentCommunity, Blueky Lite |
| **Blueky Community** | Adds to your community portal: experience blocks, points and levels, member journey, tags, paid plans | Needs FluentCommunity |
| **Blueky SSO** | One login for your own apps | None |
| **Blueky Languages** | A multilingual site without WPML or Polylang | None |
| **Blueky Course** | Online courses in stages and lessons: fixed lesson boxes edited in the block editor, learner progress, levels that unlock stages, a finish line that offers your paid product | None |

### Status and buttons on each card

| You see | It means |
|---|---|
| **Installed**, **Open** button | The addon is running; **Installed (from repo)** is a copy loaded from a developer's source. |
| **Install & activate** | Not installed. Click to install and turn on. |
| **Activate** or **Update to … & activate** | The folder exists but the addon is off. |
| **Installed …: old version** + **Update to …** or **Check for update** | The installed version is older than the latest. |
| **Requires the … plugin** or **Install the required plugin first** | Install the required plugin first. |
| **Not for sites with WooCommerce** | Blueky Lite is only for sites without WooCommerce. |
| **Not included in your License Key** | Ask Blueky to add the addon to your key. |
| **Coming soon** | The addon has no release yet. |
| **Add License Key to install** | The site has no key. |
| **Cannot reach the update server** | Blueky could not ask the server about this addon; try again later. |

## Blueky Add-ons: addons and modules that run

The **Add-ons** page has a list on the left and details on the right. The **Show** select at the top of the list has three choices: **Installed**, **Add-on store** and **Other apps** (each with a count); anyone who is not a Superadmin only sees **Other apps**. In the **Installed** tab the list has an **Add-ons** group and a collapsed **Built-in modules** group (with a count), each row with a status label. Click a row to see on the right: for an addon, **Version**, **Latest**, **Installed as** (**Plugin (updatable)** or **Loaded from repo**) and **Status**; for a module, **Type**, **Status** (**On**, or **Off (blueky_modules filter)** when a developer turned it off), **MCP abilities** (how many abilities AI can call, see [MCP](cai-dat-he-thong-ket-noi-mcp)) and **File**. **Other apps** lists the addon screens, marketing tools and rarely used entries that have left the sidebar.

Modules that ship with Blueky: Content funnel, Publishing process, Library, WebP images, Images in content, WordPress clean-up, Site connector, Blueky Labs and the Blocksy modules. [Site connector](cai-dat-he-thong-ket-noi-site) has its own guide.

## Troubleshooting

- "Couldn't install. Try again in a few minutes." Try again; if it keeps failing, [send a request](lam-quen-blueky-ho-tro).
- "Installed but not activated (missing a required plugin?)." Install the required plugin, then click **Activate**.
- "Folder already exists. Activate it in Plugins." The addon is already in the plugin folder; turn it on from the WordPress **Plugins** page.
- "You can't install plugins on this site." Use an Administrator account.

## Next steps

::: cards 2
- [](cai-dat-he-thong-cap-nhat) {download} — Keep Blueky and addons current
- [](cai-dat-he-thong-tong-quan) {settings} — Back to the Settings page
:::
