---
title: Write a doc in Markdown
nav_title: Write in Markdown
description: Open the quick edit panel to set the title, URL, icon, cover image and SEO, and write the content in Markdown right in the docs tree.
---

Click a doc in the tree to open the quick edit panel beside it, with a **Settings** tab and a **Content (Markdown)** tab. You never leave the Docs structure screen.

::: note Turn on the Markdown tools first
The **Content (Markdown)** tab and the **Markdown** button on the tree are advanced tools, hidden by default and switched on per person. Go to **Settings** › **Your profile**, section **Advanced tools**, tick **Show the Markdown outline and the Content (Markdown) tab** on the **Markdown for AI** row, then save your profile. See also [Write posts and arrange the tree in Markdown](noi-dung-markdown).
:::

## How to use it

::: steps
@step Open quick edit
Click the doc's name (or **Quick edit**). **Open full editor** takes you to the WordPress editor when you need it.

@step Fill in the Settings tab
Set the **Title**, **URL**, **Description (under the title)**, **Sidebar title**, cover image or video, and **Status**.

@step Write in the Content tab
Type Markdown. **Insert block** adds a Docs block (note, steps, tabs…); **Markdown syntax help** opens the syntax list.

@step Save
Press **Save**. Each save keeps a revision you can restore.
:::

## Fields in the Settings tab

| Label | Meaning |
|---|---|
| **Title** | The doc's name; it cannot be empty |
| **URL** | The end of `/docs/…`; sub-pages also use a single level |
| **Description (under the title)** | A short line under the title; also the SEO description when you have not entered one |
| **Sidebar title** | A short name (up to 5 words, 30 characters) in the sidebar and the Previous/Next links; empty uses the title |
| **Cover image** / **Or a YouTube video** | Shown at the top; a video replaces the cover, which is still used for shares and lists |
| **Icon** | **Choose an icon** from the Lucide set, or **No icon** |
| **Status** | **Published**, **Draft**, **Pending review**, **Private** |
| **Hide “On this page”** | Turns off the table of contents column for this doc |
| **Related articles** | Pick docs shown at the end of the page (up to 8) |
| **Search engines** | **SEO title** (up to 60 characters) and **Meta description** (up to 145 characters); empty uses the title and description above |

The SEO fields only show when an SEO plugin is active. Similar fields (named **Subtitle**, **Sidebar title**, **Sidebar icon**, **Related docs**, **Hide table of contents**) are also in the side box of the WordPress editor.

## The Content (Markdown) tab

The `---` block at the top holds the fields (title, URL, status, description, icon, SEO); delete a line to leave that field unchanged. Blocks without a Markdown form (such as complex tables) stay as `<!-- wp:… -->` lines: leave them as they are. Also:

- **Split** enlarges the panel to edit and preview side by side (leave with Esc).
- Insert images with **Choose images** then **Insert into Markdown**, and videos with **Choose a video** from the Library.
- Footnotes: write `[^1]` after the sentence and a line `[^1]: the note` anywhere.

::: caution Editing at the same time
If someone else just edited the doc, you see **Someone changed this doc after you opened it. Reload it before saving.** Press **Reload**, then save.
:::

## Next steps

See the block syntax in [Markdown blocks and syntax](trang-tai-lieu-khoi-markdown), or go back to [Docs structure](trang-tai-lieu-cau-truc) to arrange pages.
