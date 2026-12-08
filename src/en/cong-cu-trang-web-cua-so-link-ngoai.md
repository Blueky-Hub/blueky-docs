---
title: The popup shown before an outside link opens
nav_title: Outside link popup
description: Turn on the Outside links page to show a short popup (what it is, how it helps, language) before visitors leave for another domain, plus a Student login button.
---

The **Outside links** page (a Blueky module) lets you pick a few domains, for example a course site or a checkout page on another site. When a visitor clicks a link to those domains, a small popup explains where they are going, and only then a new tab opens. This page is different from the **Outside links** box in [WordPress clean-up](cong-cu-trang-web-link-ra-ngoai), which only changes how links open.

## How to use it

::: steps
@step Open the page
Go to **Settings → Advanced**, then pick **Outside links** in the select at the top of the page. The top shows an **On** or **Off** label and how many popups and domains you have.

@step Turn the module on
In the **General** section, turn on **Turn on**. While it is off, Blueky loads nothing on public pages and links work as before.

@step Add a popup
Click **Add popup**, then fill in the fields below. Click **Save**.

@step Try it on your site
Open a page with a link to the domain you just added and click it. The popup shows first, then its button opens a new tab.
:::

## The fields of a popup

| Label | Meaning |
|---|---|
| **Key** | A short name in Latin letters, digits and dashes. Put the CSS class shown next to it on a menu item (**Appearance › Menus › CSS Classes**) to open this popup from the menu. |
| **Domains** | One domain per line. Add a path to narrow it (`example.com/school` matches only that part). Subdomains count too. |
| **Label** | A small line above the title, for example "You are leaving this site". |
| **Title** | The popup title. |
| **What it is** | A point that introduces the place the visitor is going to. Leave a point empty to hide it. |
| **How it helps** | A point on how that place helps the visitor. |
| **Language** | The language of the destination. |
| **Button** | The button text. Empty: "Continue". |
| **Button link** | Used when the popup is opened from a menu item or button without its own link. A clicked link always goes to its own address. |
| **Student login** | Logged-in visitors see one button per course and group they have (FluentCommunity, granted by Blueky Lite or Community). Visitors not logged in, or with nothing yet, see the button above. |
| **Remove this popup when saving** | Tick it and click **Save** to delete. |

## Other outside links

The **Other links in a new tab** switch (in the **General** section) makes outside links that belong to no popup open in a new tab too, with `noopener`. Links on this site always open in place.

## Good to know

- The popup only shows on public pages, not in the admin area.
- The popup keeps the keyboard focus inside; press Esc to close it and focus returns to what you clicked.
- Developers and other addons can add popups with code; those show in the "Added by code" note under the list.

## Next steps

Read [Open outside links in a new tab and add nofollow](cong-cu-trang-web-link-ra-ngoai) if you only need to change how links open, or [Site tools overview](cong-cu-trang-web-tong-quan).
