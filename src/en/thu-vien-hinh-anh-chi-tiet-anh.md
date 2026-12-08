---
title: Image details, alt text and replacing a file
nav_title: Image details
description: View an image full screen, edit its title, alt text and caption, copy the link, download it and replace the file while keeping its ID and URL.
---

Click an image on the **Photos** tab to view it full screen and edit its information. The most important job here is filling in **Description for Google and blind visitors** (alt text), so Google and screen reader users understand the image.

## How to use it

::: steps
@step Open an image
Click the image card. Use **Previous** and **Next**, or the left and right arrow keys, to move between images. Esc closes the viewer, the I key opens or closes the **Info** panel, and the Delete key deletes the image you are viewing.

@step Fill in the details
In the **Info** panel, edit **Image name**, **Description for Google and blind visitors** and **Caption under the image**. Typing only marks "Unsaved changes"; click **Save** or press Ctrl+S to write them.

@step Get the link or download
Use **Copy link** on the top bar, or the address field in the info panel. **Download** saves the file to your computer.

@step Move to another image
If there are unsaved changes when you go to another image, a dialog asks: OK saves them, Cancel discards them.
:::

## Items in the Info panel

| Item | Meaning |
|---|---|
| **Image name** | Helps you find the image again in the Library; visitors rarely see it, and the search box matches it |
| **Description for Google and blind visitors** | Say briefly what the image shows, for example "Two hikers crossing rice terraces" |
| **Caption under the image** | Shown under the image when it is inserted in a post; leave empty if not needed |
| **Size** | Width × height, file size and format |
| **Uploaded** | When the image entered the site |
| **By** | The person who uploaded it |
| **Attached to** | The post or page the image was uploaded from (with a link to it) |
| **Edit image (crop, rotate)** | Opens the WordPress image edit page |
| **Where is it used?** | Lists the pages and settings that use the image; shown only to people who can edit it |
| **All details** | Opens the full image edit screen in WordPress |
| **Replace file** | Swap the image file without changing its ID and link |

People with view-only access see the fields as read-only and no **Save** button.

## Replace a file without changing the link

The **Replace file** button only appears when you turn on the **Replace file in Library** switch in the **Content tools** panel of **Settings** › **Advanced** › **WordPress clean-up**, and you are allowed to edit that image.

1. Click **Replace file** and choose the new file.
2. Read the confirmation: the original file is overwritten and cannot be recovered; the link and ID stay the same.
3. Wait for **Replacing…**, then the message **File replaced. Link and ID are unchanged.**

The new file must be the same type as the old one; otherwise Blueky says "Upload a file of the same type". One exception: a WebP image (made by [WebP images](thu-vien-hinh-anh-nen-anh)) accepts a new JPG or PNG and is compressed again at the current quality. Thumbnail sizes are rebuilt, and the LiteSpeed cache for those links is cleared if the site uses LiteSpeed Cache.

::: tip When to use it
Use Replace file when one image is in many posts and you only want to swap the picture, not edit each post.
:::

## Next steps

Go back to the [Photo library](thu-vien-hinh-anh-anh) to handle many images at once, or see how to keep images light in [Optimize and upload images](thu-vien-hinh-anh-nen-anh).
