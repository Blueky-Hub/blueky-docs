---
title: Clean up unused images in the Library
nav_title: Clean up unused images
description: Scan for images nothing uses anymore, review the list and the space you will free, untick the ones to keep, then delete them or move them to the trash.
---

**Clean up unused** finds images that sit in the Library but are no longer used by any page, post or setting, so you can delete them and save space. The button is only visible to administrators, on the toolbar of the **Photos** tab.

## How to use it

::: steps
@step Run a trial scan
Click **Clean up unused**. The dialog says **Checking every post, page, product, setting and theme option…**. This scan deletes nothing.

@step Review the result
The dialog states how many images are not used anywhere and their size, with a grid of images. If there is nothing extra you see **Every image is in use. Nothing to clean up.**

@step Untick images to keep
By default every image in the list is selected. Click an image to unselect it, or use **Select all** and **Select none**. The list shows the first 500 images; the rest are still counted ("+n more").

@step Delete
Click **Delete n images**, read the confirmation and agree. Images are deleted in batches, with progress **Deleting a/b…**.
:::

## When Blueky counts an image as "in use"

An image is kept if its file (any size) or its ID appears in any of these places:

- the content or excerpt of any post, page or product, drafts and trash included;
- a featured image, product gallery, ACF field or category image;
- the logo, site icon, a widget or a theme setting;
- a user avatar stored by an avatar plugin;
- FluentCommunity posts, comments, spaces and profiles (also when the file was moved to R2 or S3).

::: note Images used outside the site are not detected
An image used only outside this site (in emails, social posts, other sites) counts as unused. Untick those before deleting.
:::

## Delete or move to the trash

- If your site has the media trash on (`MEDIA_TRASH`), the confirmation says "Move n images to the trash" and you can restore them.
- If not, it says "Permanently delete n images" and it **cannot be undone**.
- The scan list is valid for 30 minutes. After that you get a message that the scan expired and you need to scan again.
- Blueky only deletes images from the list you just scanned and reviewed; a cleaned image cannot be sent a second time.

::: caution Back up before a big cleanup
On a site with many images and no trash, back up first. Permanent deletion has no way back.
:::

## Next steps

To stop heavy images piling up in the first place, turn on [WebP images](thu-vien-hinh-anh-nen-anh). Go back to the [Photo library](thu-vien-hinh-anh-anh) to see the images that remain.
