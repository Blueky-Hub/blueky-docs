---
title: Change site-wide fonts, colors and buttons
nav_title: Fonts, colors, buttons
description: Read and write Blocksy site-wide Customizer options such as fonts, palette, buttons and radius, with key and value type checks before writing.
---

The **Tuỳ chọn Blocksy** module reads and writes site-wide Customizer options (theme mods) such as `rootTypography`, `h1Typography` to `h6Typography`, `colorPalette` and `buttonRadius`. The header and footer have their own modules ([Header](giao-dien-blocksy-header), [Footer](giao-dien-blocksy-footer)).

## How to use it

::: steps
@step Find the option name
Ask AI to look it up with `blocksy-list-options` ([Catalog, CSS and extensions](giao-dien-blocksy-tuy-chinh)) to get the id, type and default.

@step Read the current value
AI calls `blocksy-get-options` with `keys`. A key that was never saved returns `null` (Blocksy uses its default). One read takes at most 100 keys. Without `keys` you get the list of saved keys.

@step Write the new value
AI calls `blocksy-update-options` with `values` (keys and values) and/or `remove` (a list of keys to reset to the Blocksy default). You can add `note` to label the backup.

@step Undo if needed
`blocksy-restore-options` restores the latest backup, or the one with the `backup_id` you give.
:::

## Value rules

| Type | How to write it |
|---|---|
| Switch | `"yes"` or `"no"` |
| Color | `{"default": {"color": "#hex"}}` |
| Logo (`custom_logo`) | The ID of an image in the Library |
| Typography | All 7 keys are needed: `family`, `variation`, `size`, `line-height`, `letter-spacing`, `text-transform`, `text-decoration` |
| Object value | Deep-merged into the saved value |
| Single value or list | Replaced |

Google Fonts load automatically when selected. `variation` runs from `n1` to `n9` (upright) and `i1` to `i9` (italic).

## Checks before writing

- A key that is not in the installed Blocksy Customizer catalog is refused unless you send `"force": true`. `force` is only for people with the `unfiltered_html` capability.
- A wrong type compared with the default (an object instead of a single value, or the reverse) is refused, with a pointer to the default.
- The keys `header_placements`, `footer_placements`, `nav_menu_locations`, `sidebars_widgets` and `custom_css_post_id` are always blocked here because they have their own route: the Header and Footer modules, menu assignment, widgets and Additional CSS.
- A key may only contain letters, digits, `_` and `-`, up to 64 characters.

::: tip Changing colors and fonts for the whole brand
Use the Brand profile instead of editing each slot by hand: see [Sync colors and fonts](giao-dien-blocksy-dong-bo-mau).
:::

This module keeps the 10 latest backups, shared with the ones the Brand profile creates ([Backup and restore](giao-dien-blocksy-sao-luu)).
