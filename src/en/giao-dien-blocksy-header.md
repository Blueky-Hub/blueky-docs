---
title: Edit the Blocksy header with AI
nav_title: Edit header with AI
description: Ask AI to read and rearrange the Blocksy header: logo, menu, buttons, transparent or sticky header. Every edit is backed up and can be restored.
---

The **Header Blocksy** module lets AI read and edit Blocksy's header builder (theme mod `header_placements`): where elements sit on desktop and mobile, the values of each element, and header-level settings such as transparent or sticky header. It needs the Blocksy theme and the `edit_theme_options` capability.

## How to use it

::: steps
@step Ask AI to read the current header
AI calls `blocksy-get-header`: it returns the layout per device (`desktop`, `mobile`), each row (`top-row`, `middle-row`, `bottom-row`, `offcanvas`) and position (`start`, `middle`, `end`, `start-middle`, `end-middle`), the values of every element and the list of backups. If the site never saved a header, the result is Blocksy's default (`is_default`).

@step Say what you want to change
For example: logo on the left, menu and button on the right; or a transparent header on the home page.

@step AI calls `blocksy-update-header`
Blueky backs up first, writes the change, then refreshes Blocksy's dynamic CSS. The result returns a `backup_id` and the new layout.

@step Check and undo if needed
Open the site and look. If you do not like it, ask AI to call `blocksy-restore-header`.
:::

## The three parts of an edit

| Field | Use it to | How it merges |
|---|---|---|
| `layout` | Put elements in a row and position, per `desktop` or `mobile` | Only the positions sent are replaced, others stay |
| `items` | Change the values of one element (for example `headerRowHeight` of `middle-row`) | Deep-merged into the current values |
| `settings` | Header-level settings | Deep-merged, lists are replaced |

Element ids are: `logo`, `menu`, `menu-secondary`, `button`, `search`, `cart`, `socials`, `text`, `trigger`, `mobile-menu`, `offcanvas-logo` and the rows `top-row`, `middle-row`, `bottom-row`, `offcanvas`. A duplicated element looks like `button~Xy12Ab`; the `~` and the letter case are kept. You can pass `section` to edit a header other than the active one (usually `type-1`) and `note` to label the backup.

## Transparent and sticky header

In `settings`:

- Transparent header: `has_transparent_header` set to `yes`, plus `transparent_conditions`, a list of conditions, each with a `type` (`include` or `exclude`) and a `rule` (for example `everywhere`, `front_page`, `blog`, `singulars`, `archives`, `404`, `search`).
- Sticky header: `has_sticky_header` set to `yes`.

Colors for the transparent state are set per element in `items`, for example `menu.transparentMenuFontColor`, `logo.transparentSiteTitleColor`, `button.transparentHeaderButtonFontColor`.

::: tip Look up option names before changing
Not sure what an element option is called? Ask AI to look it up with `blocksy-list-options` and `scope` set to `header` (see [Catalog, CSS and extensions](giao-dien-blocksy-tuy-chinh)).
:::

::: note Limits
People without the `unfiltered_html` capability (site admins on multisite) have HTML filtered out of the values they send. Each module keeps at most 10 backups; see [Backup and restore](giao-dien-blocksy-sao-luu).
:::

The usual next job is to [edit the footer](giao-dien-blocksy-footer) to match.
