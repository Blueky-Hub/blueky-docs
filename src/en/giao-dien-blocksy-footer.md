---
title: Edit the Blocksy footer with AI
nav_title: Edit footer with AI
description: Ask AI to change the rows, columns and widget content of the Blocksy footer. Blueky backs up before every write, widgets included, and can restore.
---

The **Footer Blocksy** module lets AI read and edit Blocksy's footer builder (theme mod `footer_placements`) and the six footer widget areas `ct-footer-sidebar-1` to `ct-footer-sidebar-6`. It needs the Blocksy theme and the `edit_theme_options` capability.

## How to use it

::: steps
@step Ask AI to read the current footer
AI calls `blocksy-get-footer`: it returns the rows and columns, the values of each element (for example `items_per_row`, `footerRowBackground`, copyright text, socials), the block content of the six widget areas and the list of backups.

@step Describe the footer you want
For example four columns: about, quick links, contact, social; the bottom row has a copyright line.

@step AI calls `blocksy-update-footer`
Blueky backs up first, writes the change, then refreshes Blocksy's dynamic CSS.

@step Check and undo if needed
Open the site and look. If you do not like it, ask AI to call `blocksy-restore-footer`.
:::

## The three parts of an edit

| Field | Use it to |
|---|---|
| `rows` | A list of rows, each with an `id` (`top-row`, `middle-row` or `bottom-row`) and `columns`, a list of columns where each column is a list of element ids (for example `[["widget-area-1"], ["copyright"]]`). A column list of `[[]]` empties the row |
| `items` | Change the values of one element, deep-merged into the current values (for example `{"middle-row": {"items_per_row": "4"}}`) |
| `widgets` | For each `ct-footer-sidebar-N`, a list of block markup strings, each string one widget |

If the footer was never saved in the Customizer, editing rows or elements may return the error "Footer section not found". To fix it, open the Customizer, go to Footer once so Blocksy saves its config, then try again.

## How widgets are handled

- When you write `widgets` for an area, the old block widgets in that area are deleted; their content stays in the backup.
- Legacy widgets (not blocks) cannot keep their content in the backup, so they are moved to Inactive Widgets.
- A widget area accepts only `ct-footer-sidebar-1` to `ct-footer-sidebar-6`; any other name is refused.
- People without the `unfiltered_html` capability have HTML filtered out of widgets and element values.

::: note Footer backups
Each backup holds the `footer_placements` config and the content of the widget areas, and up to 10 are kept. Details in [Backup and restore](giao-dien-blocksy-sao-luu).
:::

Need to change a row background or spacing but do not know the option name? Look it up with `blocksy-list-options` and `scope` set to `footer` ([Catalog, CSS and extensions](giao-dien-blocksy-tuy-chinh)). To keep the header in step with the footer, see [Header](giao-dien-blocksy-header).
