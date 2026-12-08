---
title: Back up and restore the Blocksy design
nav_title: Back up and restore
description: How Blueky backs up before AI edits the Blocksy header, footer, options or CSS, how many copies it keeps and how to restore one.
---

Every write ability in the Blocksy theme group saves a copy before it changes anything, so you can always go back. This shared part is handled by the **Blocksy dùng chung** module; it has no screen or abilities of its own, and the header and options modules need it to run.

## One backup store for each area

| What you edit | How to restore | What the backup holds |
|---|---|---|
| Header | `blocksy-restore-header` | The `header_placements` config |
| Footer | `blocksy-restore-footer` | The `footer_placements` config and the content of the footer widget areas |
| Site-wide options, and the Brand profile save | `blocksy-restore-options` | The values of the keys that were changed |
| Additional CSS | `blocksy-update-custom-css` with `restore_backup_id` | The whole CSS |

Each store keeps the 10 latest copies; older ones are dropped. Each copy has an id (date and time plus a short code), a time, a note (from the `note` field, up to 200 characters, or the name of the job, for example "Brand Profile") and a list of keys. The read abilities also return the list of backups.

## How to restore

::: steps
@step See the copies available
Ask AI to read the header, footer or options; the result includes a `backups` list.

@step Pick one
Tell AI which copy by its note or time. If you do not pick, the latest is used.

@step Restore
AI calls the matching restore ability. The current state is backed up first, so the restore itself can be undone (the result returns `undo_backup_id`).
:::

A key that had never been saved before is removed on restore, which means it goes back to the Blocksy default. Restoring filters just like writing: keys outside the allowed list (header and footer placements, menus, widgets) are skipped, and people without the `unfiltered_html` capability have HTML filtered.

## CSS refresh after a write

After every write, Blueky clears the in-request theme mod cache, rebuilds Blocksy's dynamic CSS and schedules one more rebuild on the next load by the admin, cron, REST or a logged-in person. Visitors who are not logged in cause no extra write. If the look does not change right away, reload the page once.

::: note Permissions
Everything here needs `edit_theme_options`, and CSS needs `edit_css` on top. People without the `unfiltered_html` capability have HTML filtered out of the values written.
:::

See how each ability is used in [Header](giao-dien-blocksy-header), [Footer](giao-dien-blocksy-footer) and [Site-wide options](giao-dien-blocksy-tuy-chon); the big picture is in [Blocksy theme overview](giao-dien-blocksy-tong-quan).
