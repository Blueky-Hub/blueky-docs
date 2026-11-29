---
title: Conflicts and deletes in GitHub sync
nav_title: Sync conflicts
description: Understand who wins when the site and GitHub both edit a doc, handle the Needs your attention box, kept drafts and safe ways to delete files or docs.
---

Sync never permanently deletes anything. When the site and GitHub both edit a doc, or one side deletes it, you decide with the settings below and the **Needs your attention** box on the **Docs settings** page.

## When both sides edit

The **If both change a page** setting applies to docs edited on both sides since the last sync, and to a doc's place in the tree.

| Choice | Result |
|---|---|
| **GitHub** (default, suits AI agents) | The repo version is used; the site version is kept as a draft “(site version …)” next to the doc for comparing |
| **Site** | The site version replaces the file on GitHub; git history keeps the old file |
| **Ask me** | Nothing is overwritten; the doc waits in the list for you to decide |

A `conflict` value in `docs.config.json` overrides this setting. For a doc's place in the tree, each doc is compared with the tree both sides last agreed on: the side that did not change yields, so dragging a doc in WordPress is not undone by an unrelated commit.

While you edit a synced doc, you see the notice “This page is synced with GitHub (src/….md)” along with what happens if the file on GitHub also changes.

## The Needs your attention box

This box only shows when there is something to do. The **GitHub sync…** button on the structure screen carries the number of waiting items.

| Item | Meaning and what to do |
|---|---|
| **The last sync did not finish** | Read the error shown, fix the cause, then press **Sync now** |
| **%d page(s) edited on both sides** | Nothing was overwritten; pick who wins and sync again, or open the doc, merge by hand and sync |
| **%d page(s) moved differently on both sides** | The site position was kept; with “GitHub”, the repo position applies on the next sync |
| **%d site version(s) kept as drafts** | These were overwritten by GitHub; compare, copy what you need into the real doc or the repo, then delete the draft |
| **Gone from GitHub, still on the site** | Tick the docs and press **Move to trash** (restorable) |
| **Deleted on the site, file still on GitHub** | Tick the docs and press **Delete files on GitHub** (one commit, needs a token; git history keeps them) |

## When a file is deleted in the repo

The **File deleted on GitHub** setting:

- **Ask me (button)**: the doc stays and is listed in the box above.
- **Move page to trash**: the doc goes to the WordPress trash (restorable). Docs edited on the site since the last sync are kept. Nothing is trashed when more than 20% of the docs (at least 3) vanish at once, for example from a wrong branch or an empty repo.

::: caution Permanently deleting a doc in WordPress
Emptying a doc from the trash while its file is still in the repo does not recreate the doc from the unchanged file, and it shows in the **Delete files on GitHub** list. If GitHub wins and the file changed after the deletion, the doc is recreated. The safest way is to move it to the trash instead of deleting it for good.
:::

## Reading the result after a run

After **Preview** or **Sync now**, the top shows **Preview (nothing written):** or **Synced:**, for each direction **From GitHub** and **To GitHub**. The status can be **Done**, **Partly done**, **No changes**, **Pushed** or **Nothing to do**. The groups carry counts: **New**, **Updated**, **Renamed**, **Moved to trash**, **Site version kept as draft**, **Files**, **Images**, **Conflicts**, **Notes**.

## Common errors

Each error says what happened and what to do next. The main groups: a wrong repo or branch name, a repo without a ZIP, GitHub refusing or returning an error code, a downloaded package that will not open, `docs.config.json` with invalid JSON, a missing Blueky plugin, no repo or token entered, a repo that is too large, and another sync already running (wait, then try again).

## Next steps

Go back to [Set up GitHub sync](trang-tai-lieu-github-cai-dat) to change the settings, or see [Write a doc](trang-tai-lieu-soan-bai) if you want to merge two versions by hand.
