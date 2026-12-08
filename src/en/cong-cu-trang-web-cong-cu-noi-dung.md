---
title: Duplicate pages, posts and replace Library files
nav_title: Duplicate and replace
description: Switch on Duplicate pages and posts to make a draft from existing content, and Replace file in Library to swap a file but keep its ID and link.
---

The **Content tools** box of [WordPress clean-up](cong-cu-trang-web-don-wordpress-tong-quan) has two switches: **Duplicate pages and posts** to make a draft from an existing page in one click, and **Replace file in Library** to swap an image file without fixing every place that uses it.

## Duplicate pages and posts

::: steps
@step Switch it on
Go to **Settings → Advanced → WordPress clean-up**, **Content tools** box, choose **Duplicate pages and posts** and click **Save**.

@step Click Duplicate
A **Duplicate** action appears in the row actions of the Pages and Posts lists, on the top bar while you edit or view a page, in the **Publish** box of the editor, and in Blueky's Pages and Posts trees.

@step Edit the copy
Blueky creates a draft named "<original name> (copy)" and opens its editor.
:::

The copy keeps the content, excerpt, featured image, categories, tags, order, parent page and custom fields (SEO included). It does not copy:

- the translation link (the copy becomes its own group, so the original is not linked by mistake; the original's language is kept),
- the preview link, edit lock, old URLs and any custom canonical,
- any field whose name ends in key, token, secret or hash from another plugin.

You can duplicate an item when you can edit the original and may create items of that type; attachments and menu items are not duplicated. If you cannot read the parent page (for example another person's private page), the copy sits at the top level.

## Replace file in Library

**Replace file in Library** adds a **Replace file** button to the details of each file in the Blueky Library. The new file keeps the same ID and link, thumbnails are rebuilt and the LiteSpeed cache for those links is cleared. Use it when you have a new version of an image and pages that already embed the old one should not need editing.

::: caution The original file is overwritten
When you confirm the replacement, the old file is overwritten and cannot be recovered. Keep a copy on your computer if you may need it.
:::

## Next steps

To send the draft you just duplicated to a client, read [Draft preview links and missed schedules](cong-cu-trang-web-xuat-ban). The box's sibling switches are in [WordPress clean-up: switches](cong-cu-trang-web-don-wordpress-tong-quan).
