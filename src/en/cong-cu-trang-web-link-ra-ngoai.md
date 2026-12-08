---
title: Open outside links in a new tab and add nofollow
nav_title: Outside links
description: Make links to other domains open in a new tab with noopener and nofollow, exempt some domains, and mark single menu items to open in a new tab.
---

The **Outside links** box of [WordPress clean-up](cong-cu-trang-web-don-wordpress-tong-quan) handles every link in your content that points to another domain: it opens in a new tab and tells search engines not to follow it, without you editing each link.

## How to use it

::: steps
@step Switch on Open in a new tab
Go to **Settings → Advanced → WordPress clean-up**, **Outside links** box, and choose **Open in a new tab**.

@step Choose Add nofollow
**Add nofollow** tells search engines not to follow these links. It is on by default until you choose otherwise, but it only has an effect while **Open in a new tab** is on, because it applies to those same links.

@step Exempt some domains
In **No nofollow for**, type one domain per line (for example `example.com`). Subdomains count too. Pasting a full address with `https://` or `www.` also works; Blueky keeps only the domain.

@step Click Save
Open a page that has an outside link to check.
:::

## The options

| Label | Result |
|---|---|
| **Open in a new tab** | Links to other domains in your content open in a new tab, with noopener. |
| **Add nofollow** | Adds nofollow to those links, except the domains in the box below. |
| **No nofollow for** | The exempt domains, one per line. |
| **Menu items in a new tab** | Adds a **New tab** switch to each item in **Blueky → Menu**. |

## Good to know

- Only links with a full address to another domain are changed. Internal links, `#`, `mailto:` and `tel:` stay as they are.
- Blueky changes the link only when the page is shown and never edits saved content. Turn the switch off and every link goes back to normal.
- It applies to post and page content and text widgets, not to feeds.
- Menu items that ASE had marked to open in a new tab are carried over automatically the first time.

## Next steps

To show a popup before a visitor leaves for a domain, see [The popup shown before an outside link opens](cong-cu-trang-web-cua-so-link-ngoai). See the other boxes in [WordPress clean-up: switches](cong-cu-trang-web-don-wordpress-tong-quan), or read [Draft preview links](cong-cu-trang-web-xuat-ban) if you often send drafts to clients.
