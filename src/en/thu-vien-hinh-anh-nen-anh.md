---
title: Optimize and upload images
nav_title: Optimize images
slug: optimize-and-upload-images
description: Upload images the right way, turn on WebP images so JPG and PNG convert to lighter WebP, pick a quality level and know which images are left alone.
---

Heavy images slow the whole site. Blueky tackles this in two places: when you upload, the **WebP images** module converts JPG and PNG to WebP; when a page is shown, images inserted by URL still get proper sizes and lazy loading. This page covers both and a few upload habits worth having.

## Upload images the right way

::: steps
@step Prepare the file
Name it in lowercase with dashes, for example `tour-sapa.jpg`.

@step Drop it in
Open the [Library](thu-vien-hinh-anh-anh) and drag images onto the screen. On WordPress's **Add New Media File** screen, drag files into the dashed box or click **Select Files**.

@step Add a description
Open the image in the Library and describe it in one short sentence in the **Description for Google and blind visitors** field, see [Image details](thu-vien-hinh-anh-chi-tiet-anh).
:::

::: tip Keep images under 200 KB
Big images slow the whole site. Reduce the size before uploading and let WebP images do the rest. JPG and PNG images are converted to WebP on upload when **WebP images** is on.
:::

## Turn on and tune WebP images

Open **Settings** › **Advanced** › **WebP images** (administrators only).

::: steps
@step Turn on conversion
Tick **Convert JPG/PNG uploads to WebP** (the **Convert on upload** row). The module is on by default.

@step Pick the quality
Enter a number from 1 to 100 in **Quality**. The default is 82, a good balance; use 90 or more if you need very sharp images, such as a photo portfolio.

@step Save
Click **Save**; the message **Saved.** appears.

@step Upload as usual
From now on JPG and PNG uploads are compressed automatically.
:::

## What happens to your images

| Case | Result |
|---|---|
| New JPG or PNG upload | The original is replaced by a `.webp` file; the thumbnail sizes are WebP too |
| Images already on the site | Not touched |
| GIF, SVG, AVIF | Left as they are (a GIF may be animated) |
| WebP that is not lighter than the original | The original is kept |
| Logo and favicon (images uploaded from the Logo or Favicon field of the Brand profile, or a file name containing `logo`, `favicon`, `site-icon`, `app-icon`) | Left as they are so brand colors do not shift |
| Files another plugin receives outside the Media flow (for example an outside form) | Left as they are |

IPTC and EXIF data of the original (caption, author, copyright) is kept, and photos taken on a phone are rotated the right way before saving. Conversion applies to uploads through the Library, Add New Media File, the block editor, REST, MCP and WP-CLI.

::: caution Server without WebP support
If your host cannot write WebP (GD or Imagick without WebP), the page shows a warning and images still upload normally; they are just not compressed until the host turns the feature on.
:::

## Images inserted by URL

Pages built from templates, Markdown or AI often have only an image URL, not a Library image ID. Without the ID, WordPress adds no `srcset`, sizes or loading priority, so phones may download the big original. The **Images in content** module runs in the background with no screen: it recognizes images in your site's uploads folder and adds the `wp-image-<id>` class so WordPress does the rest. Images from elsewhere, or that already have this class, are left alone. Web builders can turn it off with the `blueky_content_images` filter.

## Use it with AI through MCP

| Ability | What it does |
|---|---|
| `blueky-site/get-webp-settings` | Reports whether conversion is on (`enabled`), the quality (`quality`) and whether the server supports WebP (`supported`) |
| `blueky-site/update-webp-settings` | Turns conversion on or off and sets quality 1–100; only the fields you send change |

Both need the permission to manage site settings (administrators).

## Next steps

Older images that were not compressed stay in the Library: trim them with [Clean up unused images](thu-vien-hinh-anh-don-anh), or replace single images with a lighter version through [Image details](thu-vien-hinh-anh-chi-tiet-anh).
