---
title: Browse, filter and upload photos in the Library
nav_title: Browse and upload photos
description: Use the Photos tab of the Library to find images by name or month, upload by drag and drop or paste, and select several to copy links or delete.
---

The **Photos** tab of the **Library** shows every image on your site as a grid of cards, newest first. You search, filter by month, add images and handle many at once on this one screen. Open it from **Content system > Library**; the WordPress Media screen still opens when you need it.

## How to use it

::: steps
@step Upload images
Click **Upload**, or drag images onto the screen (a box says **Drop files to upload**). You can also paste a copied image with Ctrl+V while on the Photos tab and the cursor is not in a text field.

@step Find an image
Type in the **Search** box: the Library matches title and file name. Pick a month in the **All months** list to see only that month's images, with a count per month.

@step Open and describe an image
Click an image to view it full screen, then fill in **Alt text** in the **Info** panel. Details in [Image details](thu-vien-hinh-anh-chi-tiet-anh).

@step Handle many images
Click the checkbox on a card to select it; once something is selected, clicking any card selects it too. Hold Shift to select a range, hold Ctrl (or Cmd) to add one by one. The selection bar shows **n selected** and the buttons below.
:::

## Buttons and fields on the screen

| Label | What it does |
|---|---|
| **Photos** and **Videos** (with a count) | Switch between the two tabs; the count is the total images or videos |
| **Search** | Filter by title and file name |
| **All months** | Filter by upload month |
| **Clean up unused** | Scan for unneeded images, administrators only: see [Clean up unused images](thu-vien-hinh-anh-don-anh) |
| **Upload** | Pick files from your computer |
| **Clear selection** (the × button) | Clear the whole selection; the Esc key does it too |
| **Copy links** | Copy the addresses of the selected images |
| **Delete** | Delete the selected images, after a confirmation |

## Notes on uploading and deleting

::: caution Delete is permanent
The confirmation box says it plainly: permanently delete n file(s), this cannot be undone, and pages using them will show broken images. If your site has the media trash on (the `MEDIA_TRASH` constant), files go to the trash instead of vanishing. Only people allowed to delete posts see the **Delete** button.
:::

- The Library accepts image, video, audio and PDF files. A file that is not an image is still uploaded but does not appear in the grid: the message points you to WordPress Media.
- A file larger than the server limit is refused with a "too large" message.
- JPG and PNG images uploaded here are converted to WebP when [WebP images](thu-vien-hinh-anh-nen-anh) is on.
- The grid only draws what you can see and loads more as you scroll, so a library of tens of thousands of images stays smooth.

## Next steps

Open an image to [fill in its description and title](thu-vien-hinh-anh-chi-tiet-anh), or scan for [images that are no longer used](thu-vien-hinh-anh-don-anh) to free up space.
