---
title: "Table view: filter and handle items in bulk"
nav_title: Table view
description: Filter by status and funnel, search titles or content, then publish, move to draft, trash or restore many items in a single step.
---

The **Table view** is the flat way of seeing the tree: one row per item, with filters, a search box and bulk actions. Use it when you need to tidy many pages or articles, or to restore an item moved to the trash.

## Open the table

On a Structure screen, press **View modes** on the top bar, then choose **Table view**. The table opens inside the Blueky frame, so switching screens does not reload the page. The table's top bar has a **Tree view** button to go back to the tree (for Content funnel articles it is called **View by funnel**). To add a new item use the **Create** button (N key) on the shared Blueky top bar.

## How to use it

::: steps
@step Pick a status
The tab row above has **All**, then each status that has items with its count, and the trash last.

@step Filter and search
For Content funnel articles, pick a funnel in the filter box. Type in the **Search titles and content** box and press **Filter**. If the site uses Blueky Languages, a row of tabs (**All** and the language codes) shows one language only; Blueky remembers your choice, and each row has a button to add a missing translation (**Add the … version**).

@step Select items
Tick the box on each row, or the select-all box at the top of the table.

@step Choose an action, then Apply
Open the **Bulk action** box, choose what to do and press **Apply**.
:::

## The bulk actions

| Action | Where | Result |
|---|---|---|
| **Publish** | Every tab except the trash, when you can publish | Publishes the selected items |
| **Move to drafts** | Every tab except the trash | Puts items back to draft |
| **Move to Trash** | Every tab except the trash | Moves items to the trash, not lost yet |
| **Restore** | The trash tab | Brings items back |
| **Delete permanently** | The trash tab | Deletes for good, Blueky asks you to confirm with the item count and it cannot be undone |
| **Add to funnel** (articles), **Move to** (pages, docs) | Every tab except trash | Pick the target funnel or group in the list and the selected items move there; there is also a link on each row. Afterwards it says "n moved." |

When done, the table reports how many items it handled, for example "3 published." Pressing **Apply** without an action or items makes Blueky ask you to choose an action and at least one item.

## Columns and row links

The table has these columns: a select box, **Title**, **Status**, a category column (for articles it is **Funnel**), **Author** and **Date**. In the trash, the date column becomes **Trashed**. Under the title are three links: **Quick edit** (opens the [Quick edit](noi-dung-sua-nhanh) drawer in the tree), **Editor** and **View** (published item) or **Preview** (draft item). Each table page holds 20 items; move between pages with the two arrow buttons (tooltips **Previous** and **Next**).

::: note Need columns or filters from another plugin?
At the bottom of the table is the link **Open the full WordPress table (bulk edit, columns from other plugins)**. Blueky's table is kept lean on purpose so it opens fast and does not load other plugins' columns.
:::

## Next steps

Reorder after tidying in [Page structure](noi-dung-trang) or the [Content funnel](noi-dung-phieu-bai).
