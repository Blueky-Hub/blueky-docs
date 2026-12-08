---
title: "Content plan: the Ideas, Write, Edit board"
nav_title: Content plan
slug: write-and-publish-blog-posts
description: Follow each article through the three columns Ideas, Write and Edit on a drag-and-drop board, share a preview link and publish when it has images and content.
---

The **Content plan** is a three-column Kanban board for Content funnel articles: **Ideas**, **Write** and **Edit**. Articles move from left to right, and once published they leave the board on their own.

## Open the board

**Content plan** is the new name of the Publishing process screen. It is no longer a separate entry in the Blueky sidebar; open it at `admin.php?page=blueky&view=publishing`. The screen belongs to the Blueky **Content plan** module, so that module must be on. If the site has Blueky Languages, an **All · EN · VI** bar sits above the board: pick a language to see only the ideas and drafts in that language; ideas added there become drafts in that language.

People who cannot edit other people's posts only see their own ideas and drafts.

## The three columns

| Column | What it is |
|---|---|
| **Ideas** | Planned posts, not drafts yet |
| **Write** | Drafts with a title and description |
| **Edit** | Drafts with images, being polished |

## How to use it

::: steps
@step Jot down ideas
Type a name in the **New idea…** box in the **Ideas** column, add a **Short description (optional)** and press **Add idea**.

@step Move to Write
Press **Start writing** on the card or drag the card to the next column. The idea becomes a draft with a title, and the short description becomes the article's excerpt.

@step Add images, then Edit
A draft needs a featured image or an image in its content before it can move to the **Edit** column. Without an image the card shows **Add an image to move to Edit** and the **To Edit** button is locked. Press **Write** (or **Edit** in the Edit column) to open the article.

@step Publish
Publish in the editor or right in the [funnel Structure](noi-dung-phieu-bai). Published articles leave the board on their own.
:::

In the **Edit** column, the **Move back** arrow on a card sends the article back to **Write**. Dragging cards between columns is saved too.

## Buttons on a card

- **Write** or **Edit**: Content funnel articles open straight in the Markdown drawer of the Structure screen; regular Blog posts open the editor.
- **Get preview link**: copies a public link so others can view the draft before it is published; the message tells you until which date the link works. **Turn off link** disables the old link at once.
- **Delete**: only on **Ideas** cards; it asks "Delete this idea?" first.
- An article waiting for review is marked **Pending review** on its card.

::: caution Moves that are not allowed
An idea goes only to **Write**, not straight to **Edit**. A draft never goes back to **Ideas**. The board only moves columns, it does not publish. The board shows at most 200 ideas and 200 drafts.
:::

## Let AI work along

Three MCP abilities let an AI assistant read and update the board: `get-publishing-board`, `add-publishing-idea` and `move-publishing-item`. The assistant can only do what the connected user is allowed to do.

## Next steps

Link the article you just published into the readers' path in the [Content funnel](noi-dung-phieu-bai), then check it on the [Funnel map](noi-dung-phieu-so-do).
