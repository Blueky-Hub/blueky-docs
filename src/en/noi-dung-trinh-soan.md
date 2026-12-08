---
title: Write and edit in the detail column
nav_title: In-place editor
description: Open a post, page or doc from the list and write in the right column: type / for blocks, select text to format, paste images, use Markdown and publish.
---

With the new admin frame you do not have to open the full WordPress editor to write a post. Pick a row in the list and its content shows in the right column, ready to edit in place, like posting on social media. This page explains how to use the list and the in-place editor.

## Open the list and pick an item

In the Blueky sidebar, the **Content** group has **Posts**, **Pages** and (when the site uses Blueky Docs) **Docs**; **Products** sits in the **Sales** group. Each entry has a count on the right.

The middle column is the list:

- The search box filters as you type; no Enter needed.
- A row of status tabs with counts: **All**, **Drafts**, **Pending**, **Published** (for Products it is **On sale**), and **Scheduled** when something is scheduled.
- For **Docs**, filter chips follow the doc sets.
- Each list page holds 30 items; move between pages with **Newer** and **Older**.
- A site that uses Blueky Languages only lists items in the language you are working in. The language button at the foot of the sidebar switches language with one click.

To create something new, press **Write new** at the top of the sidebar (or the N key): the menu has **Article**, **Page**, **Guide** and templates under **From a template**.

## The top bar of the detail column

When you pick an item, the top bar of the right column has:

- a status label (for example **Draft**, **Published**) and the last-edited date;
- **View on site**: opens the published page, or a preview if it is not published yet;
- a gear button (tooltip **Address, SEO, featured image**): opens the [Quick edit](noi-dung-sua-nhanh) drawer to change the address, description, SEO and featured image;
- **Open the full editor**: opens the item in the WordPress block editor, for complex blocks.

On a phone only one column shows at a time, and **Back to list** takes you back.

Some types have no in-place editor, such as WooCommerce products or tours. For them the right column shows a summary (type, updated, author, address) with the **Open editor** and **View on site** buttons.

## Write in the editor

::: steps
@step Type the title and content
The title is the large line at the top. Type in the area below to write; click the empty area under the post to keep writing.

@step Insert blocks with /
Type **/** anywhere to open the block menu: **Text**, **Heading**, **Subheading**, **List**, **Numbered list**, **Quote**, **Image**, **Table**, **Embed**, **Code**, **Divider**, **Button**, **Columns**, **Group**, **Spacer** and **Read more**. Type a few more letters to filter.

@step Format text
Select text to show the formatting bar: **Bold**, **Italic**, **Strikethrough**, **Code**, **Link**, **Heading**, **Subheading**. For a link, enter the **Link address** and press **Apply**; **Remove link** takes it off.

@step Use the handle to the left of a block
Hover a block: **Drag to move** reorders it and the **+** (**Add a block**) opens the insert menu. On an empty line there are three quick buttons: **Image**, **Heading**, **List**.

@step Add images
Paste an image (Ctrl+V) or drag it into the post and it uploads at once. Click the ALT button on the image to add a description for screen readers and Google, or add a caption.
:::

A block the in-place editor cannot edit yet (columns, buttons, blocks with their own formatting) shows as a **Block: …** card and is kept as it is when you save. Click **Edit this block in the full editor** if you need to change it.

## Write in Markdown

The **Writing mode** button has two choices: **Write** and **Write in Markdown**. Markdown mode colors the syntax. The top is a `---` block holding the item's fields: title, address, status, description, SEO and the fields of that content type (as with Pages and Docs). When you are done, save as usual and Blueky writes both the content and these fields. For the syntax, see [Write in Markdown](noi-dung-markdown).

## Save and publish

- **Drafts autosave** a moment after you stop typing; the status line says **Unsaved**, then **Draft saved**.
- On a draft the main button is **Publish**. If you cannot publish, it is **Submit for review**.
- A published item does not autosave: the status line says **Unsaved changes**, and **Update** only works when something changed.
- If you switch to another item with unsaved changes, Blueky asks **Save your changes?** with three choices: **Save**, **Discard** or **Stay**.

::: tip Write faster
Ask AI to draft in Markdown, paste it into Markdown mode, then switch back to **Write** to fine-tune with blocks. You can switch between the two modes.
:::

## Next steps

Change the address, cover image and SEO in [Quick edit](noi-dung-sua-nhanh), or insert notes, tabs and cards with [Blueky content blocks](noi-dung-khoi). Check an article before publishing against the [Customer-first SEO article standard](noi-dung-bai-seo).
