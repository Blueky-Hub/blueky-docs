---
title: Media album for images and videos in a page
nav_title: Image and video album
description: Insert the Media album block to show images and YouTube, TikTok, Vimeo, Loom videos in one large frame with a row of thumbnails to pick from.
---

The **Media album** block puts images and videos on a page as one large frame with a row of thumbnails for the viewer to pick from. Each album holds up to 30 items. You add items from the Library or paste video links, and the block is rebuilt each time it is shown, so changing your theme does not break old albums.

## How to use it

::: steps
@step Insert the block
In the block editor, find **Media album** in the Blueky block group (keywords: album, gallery, video, slider).

@step Add images or videos
Click **Add images or videos** to upload or pick from the [Library](thu-vien-hinh-anh-anh). Or click **Add video link**, paste the link and click **Add**; Blueky checks the link and fetches the name and cover image.

@step Arrange
With an item selected use **Move left**, **Move right** or **Remove from album**.

@step Adjust the frame
Under **Frame**, choose a **Shape** and turn **Fill the frame (crop images)** on or off. Off shows whole images with bars at the sides.
:::

## Options

| Label | Meaning |
|---|---|
| **Shape** | 16/9 (default), 3/2, 4/3, 1/1 or 4/5 |
| **Fill the frame (crop images)** | On by default |
| **Description (for screen readers)** | The description of one image |
| **Video title** | The display name of one video |
| **Cover image** | **Choose cover image**, **Change cover image**, **Remove cover image**; shown before play, so worth setting for uploaded videos and Bunny Stream |

## Video links that work

YouTube (Shorts included), Vimeo, TikTok, Facebook, Instagram, Loom, Wistia, Bunny Stream or an `.mp4` link. A link that is not recognized gets the message "This link is not supported yet" with the list above. Short TikTok and Facebook links are turned into their full link.

The player only loads when the viewer clicks **Play video**, so the page loads fast. Loom, Wistia, Bunny Stream, Facebook and Instagram play in the provider's official embed.

::: note Video details are remembered for 30 days
The title, duration and cover image fetched from the platform are stored for 30 days. When a visitor opens the page, Blueky only reads the stored copy and schedules a background fetch if it is missing, so the page never waits for YouTube. In the editor the details are fetched right away so your preview is accurate.
:::

## In a Docs page written in Markdown

If you write Docs pages in Markdown, this block is `::: album` with a shape of `16/9`, `3/2`, `4/3`, `1/1` or `4/5`, plus `contain` to avoid cropping:

```markdown
::: album 3/2
- https://www.youtube.com/watch?v=AAAAAAAAAAA Introduction
- https://www.youtube.com/watch?v=BBBBBBBBBBB Walkthrough
:::
```

## Next steps

Prepare videos first in the [Video library](thu-vien-hinh-anh-video), and keep images light with [WebP images](thu-vien-hinh-anh-nen-anh).
