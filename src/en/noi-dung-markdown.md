---
title: Write posts and arrange the tree in Markdown
nav_title: Write in Markdown
description: Switch on the Markdown tools, edit each item in the Content (Markdown) tab and reorder the whole tree with the Markdown outline, also when AI writes for you.
---

Markdown is a fast way to write in plain text, and it suits asking AI to draft an article or reordering dozens of pages in one go. Blueky converts back and forth between Markdown and WordPress blocks, so saved content still opens in the normal editor.

## Switch on advanced mode

Markdown belongs to **Advanced mode** (together with AI) and is off by default so newcomers are not confused. Each person switches it on for themselves:

::: steps
@step Open Content settings
Go to `admin.php?page=blueky&view=content-settings`. The page is called **Content settings**.

@step Turn on Markdown and AI
Under **Advanced mode**, on the **Markdown and AI** line, tick **Turn on for people who write with AI in Markdown**.

@step Save
Press **Save**. From now on the tree has the Markdown button and the Quick edit drawer has a **Content (Markdown)** tab. This mode also shows **AI settings** and the **Fill with AI** button in the brand profile.
:::

New sites start with it off. On sites that already had posts when Blueky upgraded to the version with this tool, existing administrators were switched on once. Turning it off only hides the interface; the MCP abilities that write Markdown keep working. The **Write in Markdown** button in the [in-place editor](noi-dung-trinh-soan) does not depend on this mode.

## Edit one item's content

Open [Quick edit](noi-dung-sua-nhanh) and choose the **Content (Markdown)** tab. The top is a `---` block holding the item's fields (title, URL, status, description, SEO, custom fields); below it is the content.

```text
---
title: About us
slug: about-us
status: draft
description: Our story
---

## Who we are
An opening paragraph.
```

- Remove a line from the `---` block and that field stays unchanged, it is not cleared.
- Blocks with no Markdown form (complex tables, groups…) stay as `<!-- wp:… -->` lines: leave them as they are.
- Each save keeps a revision you can restore.
- The toolbar has an **Insert block** button for headings, lists, quotes, images, video, playlists, albums, collapsible Q&A, code blocks, dividers, notes, banners, steps, tabs, code groups (synced tabs), card grids, file trees, status cards, AI prompts, inline labels and footnotes. **Markdown syntax help** opens the syntax explanation.
- The **Image** button opens the WordPress **Choose images** box (pick existing images or upload, several at once) and then **Insert into Markdown**: each image becomes a `![description](link)` line at the cursor, with the description taken from the image alt text.
- The **Video** button opens a **Choose a video** box listing the videos in the Video tab of the [Library](thu-vien-hinh-anh-video): type in **Search videos** and click a video to insert it. The box also has **Add videos in Library**, **Uploaded video file** (pick a video file from the site) and **Paste a link instead** (inserts a template for you to paste a link into). If the Library has no videos yet, the box says **No videos in the Library yet.**

::: tip Footnotes
Write `[^1]` right after the sentence to annotate and add a line `[^1]: note text` anywhere. Numbers are renumbered in order; on the page, hovering the number shows the note.
:::

## Rearrange the whole tree with the Markdown outline

The **Show or hide the Markdown outline** button on the tree toolbar opens the **Markdown outline** panel: the whole tree as a text list.

```text
# Core pages {set:1}
- Home {#12}
- About {#15}
  - Team {#18}
```

Cut and paste lines to reorder, indent 2 spaces to nest (Tab and Shift+Tab; Alt+↑ ↓ moves a line with its sub-pages). Then press **Apply** (Ctrl+Enter), or **Discard** (Esc) to go back.

| You do | Result |
|---|---|
| Add a line `- Page name` without `{#ID}` | On apply, a new draft page is created and its ID added. Blueky tells you first "n new draft pages will be created" |
| Delete a line | That page goes to the trash after you confirm |
| Rename in the outline | No effect, because `{#ID}` ties the line to the page; rename in Quick edit |
| Leave an item out | The item stays at the end of its old group, and Blueky names it |

The outline reports errors by line number, for example an unknown group, a repeated `{#ID}` or a line not in the form `- Title {#ID}`. For funnels, the group heading looks like `# Funnel · Stage {set:ID}`.

## Next steps

See the blocks you can insert in [Blueky content blocks](noi-dung-khoi), or go back to [Page structure](noi-dung-trang) to use the outline on real pages.
