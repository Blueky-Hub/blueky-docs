---
title: Install and activate Blueky
nav_title: Installation
description: Install the Blueky plugin, enter your License Key, turn on the addons you need and connect AI to your site. Takes about ten minutes.
---

This page takes a WordPress site from empty to a working Blueky: the plugin is active, the License Key is accepted, the addons you need are installed and AI can connect. You do it once per site.

## Before you start

::: tip You need
- A WordPress site and an Administrator account.
- A License Key from Blueky. One key belongs to one website address; it unlocks updates and the Add-on store for Blueky and every addon the key includes. No key yet? Contact Blueky.
- WordPress 6.9 or newer if you want to connect AI (step 4).
:::

## Steps

::: steps
@step Install and activate the Blueky plugin
In WordPress go to **Plugins → Add New → Upload Plugin**, choose the Blueky zip file, install it and click **Activate**. The **Blueky** menu now appears in the admin sidebar, and the **Dashboard** page shows a **To do** box.

@step Enter your License Key
In the **To do** box click **Add License Key**, or go to **Settings → License Key**. Paste the key into the **License Key** field and click **Save License Key**. Details are in [Enter and manage your License Key](cai-dat-he-thong-ma-ban-quyen).

@step Turn on the addons you need
After you save the key, Blueky shows an **Open the Add-on store** button. Click **Install & activate** on each addon. It appears in the sidebar right away, and its settings live under **Settings → Add-ons & modules**. See [Install and manage addons](cai-dat-he-thong-addon) to learn which addon needs which plugin.

@step Install the two AI connection plugins
If **To do** has a **Connect AI to this site (MCP)** line, click **Install & activate**. Blueky installs **MCP Adapter** and then **Enable Abilities for MCP** from WordPress.org. To connect Claude, read [Connect Claude and AI agents to your site](cai-dat-he-thong-ket-noi-mcp).

@step Do the first job
Open **Settings**: the **Start here** box lists what is left. After the License Key come **Fill in the brand profile**, then **Check site info** and **Add AI keys**. The brand profile matters most because AI reads it before writing pages.
:::

## Check it worked

- **License Key** page, **Connection** row: a green **Connected.** label.
- **Updates** page: each plugin says **Up to date** or **Update available**, with no error.
- **Dashboard**, **Update server** card: the label **Connected**.
- **Dashboard**, **Connect an Agent (MCP)** box: the label **Ready** (the **AI connection (MCP)** box only shows while an MCP plugin is missing).
- The left column of **Settings** has no red dot.

## Troubleshooting

| You see | What to do |
|---|---|
| "The key is invalid or revoked" | Paste it again from the email you received, or contact Blueky. |
| "This key belongs to another domain" | Ask Blueky to add your domain to the key. |
| "Your License Key does not include this add-on" | The key does not cover that addon; ask Blueky to add it. |
| Chip "Needs WordPress 6.9+" | Update WordPress, then install the MCP plugins again. |
| "Ask an administrator to install" | Your account may not install plugins. |

Still stuck? [Send a request to Blueky](lam-quen-blueky-ho-tro).

## Next steps

::: cards 2
- [](cai-dat-he-thong-tong-quan) {settings} — See what the Settings page holds
- [](cai-dat-he-thong-thiet-yeu-truoc-seo) {list-checks} — Set up site info before turning on SEO
:::
