---
title: Docs MCP abilities for Claude
nav_title: MCP abilities
description: Look up the Docs MCP abilities that let Claude list, read, create and edit docs and run GitHub sync through the Blueky AI connection.
---

Once you have connected your site to Claude through MCP (the AI connection), Docs adds eight abilities so AI can work with your docs. Their labels and descriptions are English only because they are written for AI. Abilities run with the rights of the connected WordPress account: they can only edit docs that account can edit.

## Doc abilities

| Ability | What it does |
|---|---|
| `blueky-docs/list-docs` | Lists the doc tree in order (id, title, parent, depth, status, set, language, URL, description, icon) with the sets. Filter by `set`, `lang`, `status`, `search` |
| `blueky-docs/get-doc` | One doc, with its body as Markdown (default) or raw blocks |
| `blueky-docs/create-doc` | Creates a doc from Markdown or blocks. A draft by default; set `parent` to nest, `menu_order` for position, `set` for top-level docs, `lang` when multilingual |
| `blueky-docs/update-doc` | Changes only the fields you send: title, body, description, icon, status, `parent`, `menu_order`, `set` |

`status` accepts `draft`, `pending`, `publish`, `private`. Without the right to publish, the doc becomes pending review. Markdown bodies should not repeat the title with `#`; start at `##`. Call `list-docs` before creating so the doc goes under the right parent.

## GitHub sync abilities

| Ability | What it does |
|---|---|
| `blueky-docs/sync` | Two-way sync; parameters `repo`, `branch`, `direction`, `dry_run`, `force`, `overwrite` |
| `blueky-docs/sync-pull` | Pull only, from the repo to the site |
| `blueky-docs/sync-status` | Repo, branch, schedule, direction, conflict policy, last synced commit and the last run's result |
| `blueky-docs/sync-delete` | A deliberate delete, doc by doc (`lang/key`), with no delete-all |

Use `dry_run` first to see what would change. `sync-delete` with `side` set to `wp` moves docs that vanished from the repo to the trash; `repo` deletes from GitHub the files of docs sitting in the trash (needs a token). Ask the user before calling it.

::: note The token never goes through MCP
The GitHub token and the webhook secret are never exposed through MCP. Paste the token on the **Docs settings** page; see [Set up GitHub sync](trang-tai-lieu-github-cai-dat).
:::

## Next steps

Understand sync results in [Conflicts and deletes in GitHub sync](trang-tai-lieu-github-xung-dot), and the writing syntax in [Docs blocks and Markdown syntax](trang-tai-lieu-khoi-markdown).
