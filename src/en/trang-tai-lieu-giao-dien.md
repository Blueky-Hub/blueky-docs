---
title: Docs appearance settings
nav_title: Appearance
description: Choose technical docs or a help center, set the greeting, top bar menu and support link, and add a docs index with a shortcode.
---

The **Appearance** section in **Docs settings** (Blueky › Settings › Addon group) decides how `/docs/` looks. Only administrators see this screen.

## How to use it

::: steps
@step Open Docs settings
On the **Docs structure** screen, press **Docs settings…**, then find the **Appearance** section.

@step Choose a layout
Choose **Technical docs** or **Help center** (see the table below).

@step Set the greeting, menu and support link
Fill in **Greeting**, pick the **Top bar menu**, and edit **Support link** if needed.

@step Save
Press **Save**. The notice **Appearance saved.** appears at the top.
:::

## Options

| Label | Meaning |
|---|---|
| **Layout** › **Technical docs** | Tree sidebar, table of contents, link map |
| **Layout** › **Help center** | Home page with a big search box and category cards with article counts; one-column articles; made for customers |
| **Greeting** | The greeting line on the help center home page; empty shows “How can we help?” |
| **Top bar menu** | A menu shown in the middle of the top bar; a menu item with the CSS class `bkd-cta` becomes the highlighted button on the right; on phones everything goes into the Menu button |
| **Support link** | The “Need more help? Send a support request” row at the end of each doc; empty uses the Blueky Support request form; tick **Hide** to turn it off |
| **Multilingual** | Switch for several languages; only shown when the site does not use the Blueky Languages addon (see [Multilingual docs](trang-tai-lieu-da-ngon-ngu)) |
| **Language address** | Only shown when the site uses Blueky Languages and has two or more languages. **Before /docs** (for example `/vi/docs/…`, the default, like the rest of the site) or **After /docs** (for example `/docs/vi/…`). The other form redirects (301) to the one chosen |

**Top bar menu** has **Edit** and **New menu** links to the WordPress menu screen. The menu location is named **Docs top bar** under Appearance › Menus.

## Templates and shortcode

- Block themes get two templates in the site editor: **Single doc** and **Docs index**. Classic themes such as Blocksy use the addon's own template.
- Insert a docs index into any page with the shortcode `[bk_docs_index]`: one box per set listing the docs and the total word count.
- Docs pages run in their own frame (top bar, dark mode, full-height sidebar) and load only Docs' own CSS, so they stay fast and rarely break.

::: note One layout for the whole site
The layout applies to every doc set of the site; you cannot set it per set.
:::

## Next steps

See what visitors get in [What visitors see](trang-tai-lieu-doc-tren-web), then go back to [Docs structure](trang-tai-lieu-cau-truc) to arrange pages.
