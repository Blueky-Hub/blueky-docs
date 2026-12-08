---
title: Clean up unused images in the Library
nav_title: Clean up unused images
description: Scan for images nothing uses anymore, see why and how much space you free, pick the ones to clean up and move them to a 30-day trash you can restore from.
---

**Clean up unused** finds images that sit in the Library but are no longer used by any page, post or setting, so you can delete them and save space. The button is only visible to administrators, on the toolbar of the **Photos** tab.

## How to use it

::: steps
@step Run a trial scan
Click **Clean up unused**. The dialog says **Checking every post, page, product, setting and theme option…**. This scan deletes nothing. Images uploaded in the last 7 days are skipped because they are usually still being used in a draft.

@step Review the result
The dialog states how many images are not used anywhere and their size, with a grid of images. If there is nothing extra you see **Every image is in use. Nothing to clean up.** Each image has a **Why is this unused?** button that explains where Blueky looked and found nothing.

@step Pick the images to clean up
By default nothing is selected (**Nothing is selected. Tap the images you want to remove.**). Click an image to select it, or use **Select all** and **Select none**. **Select all** asks you to confirm because it can include images not shown in the grid; those are still counted ("+n more"). Language copies that share one file count as one image: if none is used they are cleaned up together, and if one is used the whole group is kept.

@step Move to the trash
Click **Move n images to the trash**, read the confirmation and agree. Images move in batches, with progress **Moving to the trash a/b…**. An image that came into use after the scan is kept and Blueky tells you how many were kept.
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

## Trash and restore

- Clean up **always moves images to the trash**, even if the site has not turned on the media trash. The files stay untouched on the server.
- Images stay in the trash for the WordPress number of days (the `EMPTY_TRASH_DAYS` constant, 30 by default). When the days run out they are deleted for good.
- Open the **Trash** tab in the Clean up dialog to see cleaned images with the days left ("n days left"). Select images and click **Restore n images** to put them back in the Library. **Back to unused images** returns to the scan list.
- If the site sets `EMPTY_TRASH_DAYS` to 0 (trash off), Blueky does not clean up and says nothing was deleted, to avoid permanent deletion.
- The scan list is valid for 30 minutes. After that you get "The scan expired. Scan again."
- Blueky only cleans up images from the list you just scanned and reviewed; a cleaned image cannot be sent a second time.

::: caution Still back up before a big cleanup
Images in the trash can be restored, but once the days run out they are gone. On a site with many images, back up first.
:::

## Next steps

To stop heavy images piling up in the first place, turn on [WebP images](thu-vien-hinh-anh-nen-anh). Go back to the [Photo library](thu-vien-hinh-anh-anh) to see the images that remain.
