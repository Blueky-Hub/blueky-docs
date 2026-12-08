---
title: Browse, filter and upload photos in the Library
nav_title: Browse and upload photos
description: Use the Photos tab of the Library to find images by name or month, upload by drag and drop or paste, and select several to copy links or delete.
---

The **Photos** tab of the **Library** shows every image on your site as a grid of cards, newest first. You search, filter by month, add images and handle many at once on this one screen. The Library is no longer a sidebar entry; open it at `admin.php?page=blueky&view=media`. The WordPress Media screen still opens when you need it.

## How to use it

::: steps
@step Upload images
Click **Upload**, or drag images onto the screen (a box says **Drop files to upload**). You can also paste a copied image with Ctrl+V while on the Photos tab and the cursor is not in a text field.

@step Find an image
Type in the **Search name, description, file…** box: the Library searches without regard to accents in the name, description, caption and file name. Use the filter boxes below (see the table) to narrow down, for example pick a month in **All months** to see only that month's images, with a count per month.

@step Open and describe an image
Click an image to view it full screen, then fill in **Description for Google and blind visitors** in the **Info** panel. Details in [Image details](thu-vien-hinh-anh-chi-tiet-anh).

@step Handle many images
Click the checkbox on a card to select it; once something is selected, clicking any card selects it too. Hold Shift to select a range, hold Ctrl (or Cmd) to add one by one. The selection bar shows **n selected** and the buttons below.
:::

## Buttons and fields on the screen

| Label | What it does |
|---|---|
| **Photos** and **Videos** (with a count) | Switch between the two tabs; the count is the total images or videos |
| **Search name, description, file…** | Search without regard to accents in the name, description, caption and file name |
| **All months** | Filter by upload month |
| **All types** | Filter by type: **Photos**, **SVG**, **Video files** |
| **Used or not** | **In use** or **Not used**, from the latest Clean up scan; administrators only. Next to it are the scan time and a **Check again** button |
| **All languages** | Filter images by language, when the site uses Blueky Languages |
| **Sort** | **Newest first** or **Largest first** |
| **Clean up unused** | Scan for unneeded images, administrators only: see [Clean up unused images](thu-vien-hinh-anh-don-anh) |
| **Upload** | Pick files from your computer |
| **Clear selection** (the × button) | Clear the whole selection; the Esc key does it too |
| **Copy links** | Copy the addresses of the selected images |
| **Delete** | Delete the selected images, after a confirmation |

## Notes on uploading and deleting

::: caution Delete moves to the trash, but check where it is used first
Click **Delete** and the **Delete n file(s)?** box looks for pages and settings that use the image (**Looking for pages and settings that use it…**). If nothing uses it the box says **Not used anywhere on the site.**; if it is in use it lists the places ("In use in n place(s). Deleting it leaves these without the image") and the button becomes **Delete anyway**. Files go to the trash and can be restored for the WordPress trash days in **Clean up unused** › **Trash**. Only when the site turns the trash off (`EMPTY_TRASH_DAYS` is 0) is the button **Delete for good**, and it cannot be undone. Only people allowed to delete posts see the **Delete** button.
:::

- The Library accepts image, video, audio and PDF files. A file that is not an image is still uploaded but does not appear in the grid: the message points you to WordPress Media.
- A file larger than the server limit is refused with a "too large" message.
- JPG and PNG images uploaded here are converted to WebP when [WebP images](thu-vien-hinh-anh-nen-anh) is on.
- The grid only draws what you can see and loads more as you scroll, so a library of tens of thousands of images stays smooth.

## Next steps

Open an image to [fill in its description and title](thu-vien-hinh-anh-chi-tiet-anh), or scan for [images that are no longer used](thu-vien-hinh-anh-don-anh) to free up space.
