---
title: Quick edit a page or article right in the tree
nav_title: Quick edit
description: Open the Quick edit drawer to change title, URL, cover image, status and SEO, then publish, duplicate, share a preview link or delete the item.
---

**Quick edit** is the drawer that slides in from the right when you click the title (or the pencil button) of a row in the tree. It gathers the settings you change most for a page or article, so you do not need the full editor just to fix a word in a title.

In the **Posts**, **Pages** or **Docs** list, the same fields sit behind the gear button (tooltip **Address, SEO, featured image**) on the top bar of the right column. See [Write and edit in the detail column](noi-dung-trinh-soan).

## The tabs in the drawer

- **Settings**: the fields below.
- **Content (Markdown)**: write the content in Markdown. This tab only shows once you have switched on the Markdown tools, see [Write in Markdown](noi-dung-markdown).

The drawer has **Save** (Ctrl+S), **Close** (Esc) and **Open full editor**. The Markdown tab also has a **Split** button: it enlarges the drawer so you write side by side with a preview. If you close the drawer or switch item with unsaved changes, Blueky asks first.

## Fields on the Settings tab

Which fields show depends on the kind of item: pages have part of them, articles of the Content funnel have a few more.

| Field | On | What it does |
|---|---|---|
| **Title** | Pages, articles | The displayed name of the item |
| **URL** | Pages, articles | The last part of the address |
| **Description (excerpt)** | Articles | A short summary of the article |
| **Cover image** | When the item type has a featured image | **Choose cover image**, **Use as cover**, **Change**, **Remove** |
| **Or a YouTube video** | Articles | A video shown at the top of the article instead of the cover; the cover is still used for shares and lists |
| **Status** | Pages, articles | **Published**, **Draft**, **Pending review**, **Private** |
| **Search engines** | When the site has an SEO plugin | **SEO title** and **Meta description**; empty means the title and description above are used |
| **Related articles** | Articles | Pick other Content funnel articles; shown at the end of the article |
| **Funnel**, **Leads to…**, **Product page** | Funnel articles | See [Content funnel](noi-dung-phieu-bai) |

If no SEO plugin is active, the drawer says "No SEO plugin is active, so SEO fields are hidden". A non-YouTube link in the video box says "Not a YouTube link."

## Buttons on the row

Each row has a group of action buttons. Which ones show depends on the status and your permissions.

- **Quick edit** (pencil) and **Edit as Markdown**.
- **View** (published item) or **Preview** (draft item), opening in a new tab.
- **Duplicate**: creates a draft whose name ends with "(copy)", then opens the copy's edit screen. This button exists only when the **Duplicate pages and posts** switch is on in **Settings** › **Advanced** › **WordPress clean-up**.
- **Copy public preview link**: for items that are not published yet (draft, pending, scheduled).
- **Publish**: publishes a draft item right on the row.
- **⋯ More actions**: **Nest under the item above**, **Move out one level**, **Sub-page** and **Move to trash**.

### The public preview link

Anyone with the link can view the item before it is published, with no login. The link expires after the number of days set in the **Draft preview links** switch (**Settings** › **Advanced** › **WordPress clean-up**, default 30 days) and ends as soon as the item is published. The link is not indexed by search engines and is never cached. A private item never gets a public link. You need permission to edit and to publish the item to create one.

### Deleting an item

Blueky asks "Move … to the trash?" and says so when sub-pages go with it. If the page has a special job (home page, cart…), the question carries a warning. The item is not deleted for good: restore it from the trash in the [Table view](noi-dung-bang). The message after the move has an **Open trash** link that goes straight to the table’s trash tab.

::: tip Two people editing
If someone else changed the item after you opened the drawer, Blueky says "Someone changed this item after you opened it" and shows a **Reload** button. Reload before saving so you do not overwrite their change.
:::

## Next steps

To change many items, try [dragging to arrange the tree](noi-dung-sap-xep) or edit the whole outline in [Markdown](noi-dung-markdown).
