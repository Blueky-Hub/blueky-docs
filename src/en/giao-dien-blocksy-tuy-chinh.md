---
title: Blocksy option catalog, CSS and extensions
nav_title: Options, CSS, extensions
description: Look up every Blocksy Customizer option, edit Additional CSS with backups, and turn Blocksy Companion extensions on or off through AI.
---

The **Blocksy Customizer** module covers three supporting jobs: looking up the option catalog before you edit, editing Additional CSS, and turning Blocksy Companion extensions on or off. It needs the Blocksy theme; the permission for each job is noted below.

## Look up the option catalog

The `blocksy-list-options` ability lists every Customizer option, read from the Blocksy and Companion installed on the site, so ids, types and defaults always match this site. Each row has the id, type (for example color picker, typography, switch, spacing), label, panel, default and the saved value.

| Parameter | Meaning |
|---|---|
| `scope` | `customizer` (default, site-wide options), `header` or `footer` |
| `item` | For `header` or `footer`: an element id, or `settings` for header-level or footer-level settings. Leave empty to list the available elements |
| `search`, `panel` | Filter by text in the id or label, or by panel (for example `general`, `header`, `footer`, `blog_posts`, `woocommerce`) |
| `offset`, `limit` | Paging, 100 rows by default, up to 500 |
| `include_current` | Whether to include the saved value (on by default) |

The result has a `write_with` line that says which ability to write with: site-wide options go through `blocksy-update-options` ([Site-wide options](giao-dien-blocksy-tuy-chon)), header and footer elements go through `items` of [Header](giao-dien-blocksy-header) and [Footer](giao-dien-blocksy-footer).

## Additional CSS

- `blocksy-get-custom-css` returns the CSS in use and the list of backups (id, time, note, length).
- `blocksy-update-custom-css` replaces (`mode` is `replace`, the default) or appends to (`append`) Additional CSS. You can pass `restore_backup_id` to restore a backup instead of writing new CSS.
- Before every write or restore, the current CSS is backed up.
- It needs the extra `edit_css` capability (on multisite, super admins only). The CSS must not contain `</`.
- Additional CSS is limited to 500 KB, counted after appending in `append` mode; above that the ability returns an error and writes nothing. The backup note (`note`) is limited to 200 characters.

::: tip Prefer the built-in options
For colors, use palette variables such as `var(--theme-palette-color-1)` or a Customizer option, and write CSS only when no option does the job.
:::

## Blocksy Companion extensions

- `blocksy-list-extensions` lists extensions: id, name, whether it is on, whether it is available on the site and whether it needs Pro. Blocksy Companion must be running.
- `blocksy-set-extension` turns an extension on or off (parameters `id` and `active`). It goes through Companion's own API, so the extension's activation steps still run. It needs the `install_plugins` capability. An extension that is not available on the site (for example it needs a Pro license) is refused.
- Once turned on, the extension's options appear in `blocksy-list-options`.

How to restore the backups: [Backup and restore](giao-dien-blocksy-sao-luu).
