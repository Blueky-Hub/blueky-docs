---
title: Choose your permalink structure
nav_title: Permalinks
description: Pick the Post name format for short, readable addresses, learn when Save Changes fixes page-not-found errors and why you should not change it on a live site.
---

**Permalinks** set the address format of posts and pages, for example `/tour-sapa/`. A short, readable format helps visitors and Google understand what a page is about. It sits in the **System & advanced** group (marked "rarely needed") of the [Settings page](cai-dat-he-thong-tong-quan), or in the **One-time setup** group of the left column.

## How to use it

Open **Settings → Permalinks**. This is the permalink settings page of WordPress, with the **Quick guide** box beside it.

::: steps
@step Pick Post name
Addresses like /tour-sapa/ are short and readable for Google.

@step Save Changes
Saving also fixes most "page not found" errors after moving a site.
:::

::: caution Do not change it on a live site
Changing this on a site with traffic breaks old links that were shared or listed on Google. Ask the person in charge first. On a new site with no content you can change it freely.
:::

## How it relates to the AI connection

The MCP address of the site depends on this setting. With pretty permalinks the address looks like `/wp-json/mcp/...`; without them Blueky gives an address like `?rest_route=/mcp/...`. If you change the format after connecting Claude, copy the address again from the **Connect an Agent (MCP)** box, see [Connect through MCP](cai-dat-he-thong-ket-noi-mcp).

## Troubleshooting

- After moving a site many pages say "not found": open this page and click **Save Changes** without changing anything.
- Old posts lose their address after you change the format: change back to the old format, then plan redirects before you change for real.

## Next steps

::: cards 2
- [](cai-dat-he-thong-thiet-yeu-truoc-seo) {list-checks} — What to do before turning on SEO
- [](cai-dat-he-thong-thong-tin-trang-web) {settings} — Site name, homepage, time zone
:::
