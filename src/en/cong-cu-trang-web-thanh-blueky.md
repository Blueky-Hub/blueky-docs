---
title: The Blueky bar on your site
nav_title: Blueky bar
description: The floating bar at the bottom of a page while you are logged in: go to admin, edit the current page, view as a visitor, preview on a phone, hide it.
---

When you are logged in and open a page on your site, Blueky hides the WordPress admin bar and shows the **Blueky bar** instead: a floating bar in the middle of the bottom edge. The WordPress bar leads to the WordPress dashboard and often covers the theme's header and menu on phones; the Blueky bar avoids both problems.

The bar shows for people who can edit posts (`edit_posts`) on every page of the site. It does not show in the FluentCommunity portal, in the Customizer preview or on standalone form pages (Fluent Forms), where it would cover the form.

## Buttons on the bar

| Button | What it does |
|---|---|
| **Blueky logo ▾** (labelled **Blueky menu**) | Opens a menu: **Back to admin**, **Support tickets** (when tickets are waiting, with the count), **Customize** (opens the Customizer on the page you are viewing), **Log out**. When something waits, the button shows a dot and "n waiting". |
| **Edit this page ▾** | **Visual** (or **Edit this page**) opens the block editor; **Markdown** opens the Markdown editor right on the page. Category and tag pages show **Edit** with the kind of item. |
| **View as** | **Admin**, **Member** (needs Blueky Community), **Visitor**. See [View as](cong-cu-trang-web-xem-nhu). |
| **Computer / Phone** | **Phone** opens this page in a 390 px frame inside the tab, so you can preview on a phone and share the screen. **Computer** goes back to the normal view. |
| **Refresh this page** | Clears the LiteSpeed cache of the page you are viewing only; shown only when the site has LiteSpeed Cache. |
| **First visit** | Clears what the chat remembers: invite already shown, gift already tapped, open tab, so you can test as a new visitor. |
| **Hide bar** | Collapses the bar into a round button with the logo; click it to bring the bar back. Your browser remembers the choice. |

On phones the bar starts collapsed as a round button. On narrow screens under 768 px only icons show, and names appear in a tooltip on tap or hover.

## How to use it

::: steps
@step Open the page to work on
Log in and open a page on your site.

@step Choose the job
Click **Edit this page** to edit, **Phone** to preview on a phone, or the logo button to go back to admin.

@step Collapse it when not needed
Click **Hide bar** (the x) to give the screen back; click the round logo button to open it again.
:::

## Good to know

- The **Markdown** item shows only if you turned on **Markdown for AI** under **Advanced tools** in your profile, and the content type has a Structure screen (Pages, Docs, Content funnel…).
- A page shown inside the phone frame has no bar (its address carries `bk_frame=1`).
- While you view as a visitor, the bar shrinks to a small **Phone** button in the corner.
- Developers can turn the bar off with the `blueky_front_bar` filter.

## Next steps

Try [View as](cong-cu-trang-web-xem-nhu) to check what visitors see. To slim the WordPress top bar instead, see [Safe defaults and a quieter admin](cong-cu-trang-web-an-toan-quan-tri).
