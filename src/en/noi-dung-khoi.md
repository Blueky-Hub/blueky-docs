---
title: "Blueky content blocks: notes, steps, tabs, cards, video"
nav_title: Blueky content blocks
description: A lookup of the blocks in the Blueky group of the editor, including notes, steps, tabs, card grids, status cards, AI prompts, video and albums.
---

Blueky adds a set of blocks to the editor, listed in the **Blueky** group. You can use them in pages, Content funnel articles and any content written with blocks, even on a site without Blueky Docs. The same set can be written in [Markdown](noi-dung-markdown), so an AI drafting an article creates exactly the blocks below.

## List of blocks

| Block | Use it for | Main options |
|---|---|---|
| **Aside** | An emphasis box in an article | Type: **Note**, **Tip**, **Caution**, **Danger**; optional title; the content is child blocks |
| **Banner** | A one-line notice across the page | Same types as Aside; one line of text |
| **Steps** | Numbered how-to steps | Each **Step** has a step name and holds child blocks (paragraphs, images, code…) |
| **Tabs** | The same content in several variants | Each **Tab** has a name; a **Sync key** makes tab groups with the same key switch together and remember the choice. Tabs holding only code show as a compact code group |
| **Card grid** | A grid of cards or link cards | 1 to 4 columns (default 2); each **Card** has an icon, title, description and link |
| **File tree** | Show a file structure | Indent 2 spaces per level, end folders with `/`, start a line with `*` to highlight it, `# note` after a name |
| **Status card** | A small card showing a state | **Label**, **Status** with **Status colour**, **Title**, **Meta** (separate with `·`) |
| **Copy prompt** | A prompt box to paste into an AI assistant | The prompt text; **Button label** (default **Copy prompt**, and **Copied** after a click) |
| **Video** | A video player | A YouTube, Vimeo, TikTok, Facebook or Instagram Reel link, a `.mp4`, `.webm`, `.mov` file or an `.m3u8` stream; **Title**, cover image, ratio (auto, 16:9, 9:16, 4:3, 1:1, 21:9), caption, chapters |
| **Video playlist** | Several videos as a playlist | A title; a list of links with names, or one YouTube playlist link |
| **Media album** | A gallery of images and videos | Add images or videos, add a video link, frame, frame ratio, fill the frame, image description, up to 30 items |

An **Ecosystem products** block is added when the site uses the Site connector module, to insert products taken from a connected site.

## Insert a block

::: steps
@step Open the editor
Open the page or article with **Open full editor** from the [Quick edit](noi-dung-sua-nhanh) drawer.

@step Find a Blueky block
Press the insert button, type the block name (for example "Steps") or open the **Blueky** group.

@step Fill in the content
Fill in directly on the block; options such as type, column count and ratio are in the right sidebar. The **Video** block has a **Get chapters from YouTube** button.
:::

## Details worth knowing

- A video shows only a cover with a play button; the player loads when the viewer clicks, so the page stays light. A link that is not recognised makes the block say so.
- Every block is dynamic: the data lives in attributes and Blueky builds the HTML when displaying. That way changing the design later does not break old blocks.
- Small coloured labels inside text (**Inline label**) come in four kinds: ok, info, warn, muted.

## Next steps

Try writing a whole page in [Markdown](noi-dung-markdown), or go back to [Page structure](noi-dung-trang) to put the page you just wrote in the right group.
