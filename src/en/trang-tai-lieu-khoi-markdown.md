---
title: Docs blocks and Markdown syntax
nav_title: Blocks and syntax
description: Look up the Markdown syntax and Docs blocks such as notes, steps, tabs, cards, video and albums to write good-looking pages without code.
---

Docs are written in plain Markdown plus Docs blocks that start with `::: name` and end with `:::`. The site turns them into WordPress blocks and back again when you reopen a doc to edit. The `bkd/*` blocks come from the Blueky plugin, so Blueky only needs to be running.

## Plain Markdown

| Write | Result |
|---|---|
| `## Heading` to `######` | Headings; start at `##` because the page title is already the H1 |
| `**bold**`, `_italic_`, `` `code` `` | Text formatting |
| `- item` or `1. item` | Lists, indent two spaces to nest |
| `> quote`, `---` | Quote, separator |
| A code block with a language name | Code block with a language label |
| A table using `\|` | Table; the second row sets alignment (`:---`, `:---:`, `---:`) |
| `[text](page-key)` | Link to another doc |
| `![description](/assets/…)` on its own line | Image |
| `[^1]` and a line `[^1]: note` | Footnote |

## Docs blocks

| Block | Use it for |
|---|---|
| `::: note`, `tip`, `caution`, `danger` | A note with an optional title |
| `::: banner tip` | A one-line banner |
| `::: steps` with `@step Name` | Numbered steps |
| `::: tabs` with `@tab Label` | Tabs; add a key after `tabs` so groups with the same key switch together |
| `::: cards 2` | A card grid (1 to 4 columns): `- [Title](key) {icon} — text` |
| `::: details Question` | A collapsible Q and A box |
| `::: status` | A status card with `eyebrow:`, `badge:`, `title:`, `meta:` |
| `::: video link Title` | Player for YouTube, Vimeo, mp4/webm/mov files or m3u8 streams |
| `::: playlist` | A YouTube-style playlist |
| `::: album 3/2` | An image or video gallery |
| A code block named `tree` | A file tree |
| A code block named `prompt` | An AI prompt box with a copy button |

A card with an empty title (`[](key)`) takes the target doc's title. A video only loads its player when the visitor presses play, so the page stays light.

## Frontmatter

In the **Content (Markdown)** tab and in the GitHub repo, each doc starts with a `---` block holding `title` (required), `slug`, `status` (`publish`, `draft`, `private`, `pending`), `description`, `icon` and `hide_toc: true`. Other keys are kept as they are during sync.

::: tip Want a real example?
Insert a block with **Insert block** in the edit panel and look at the Markdown line it produces. The full guide is **Markdown syntax help** inside the panel.
:::

## Next steps

Go back to [Write a doc](trang-tai-lieu-soan-bai) to apply it, or write straight in the GitHub repo by following [Set up GitHub sync](trang-tai-lieu-github-cai-dat).
