---
title: Add links, channels and playlists to the Video library
nav_title: Video library
description: Collect YouTube, TikTok, Facebook and Instagram Reel videos in the Library Videos tab, follow channels or playlists for new videos, and watch them on the site.
---

The **Videos** tab of the **Library** is your site's video collection: paste a video, channel or playlist link and Blueky fetches the title, cover image and length, and lets you watch it right in the admin. YouTube channel and playlist sources are checked for new videos every hour.

## How to use it

::: steps
@step Open the Add video link dialog
Open the **Library** (`admin.php?page=blueky&view=media`), switch to the **Videos** tab and click **Add video link**. The dialog that opens is titled **Add video link** and takes YouTube, Shorts, TikTok, Facebook, Instagram and Vimeo links. The button only shows for people who can edit other people's posts.

@step Paste links
Paste links into the box, one per line (up to 30 links at a time). Accepted: YouTube videos, Shorts, TikTok, Facebook Reels, Instagram Reels, Vimeo; YouTube channel links (`youtube.com/@channel-name`); YouTube playlist links, unlisted playlists included.

@step Click Add
The message **Added n video(s)** appears. Any link that failed is listed in the dialog so you can fix it.

@step Watch and filter
Switch to the **Videos** tab and click a card to watch. Use the filter chips above the grid.
:::

## Channels and playlists

A channel or playlist link imports all its videos and is followed: Blueky checks for new videos every hour. Large channels are added in batches of 100 videos while the page is open; publish dates and Shorts labels are filled in the background.

The filter chips at the top of the tab:

| Chip | Shows |
|---|---|
| **All** | Every video |
| **YouTube**, **Shorts**, **TikTok**, **Reel**, **Vimeo** | By type (a chip only appears when there are videos of that type) |
| Each channel or playlist name | That source's videos |
| **Single videos** | YouTube, Vimeo or Shorts videos added one by one, outside the followed channels |

Click the three dots next to a channel chip to open its menu:

- **Sync now**: fetch new videos right away, with the time of the last sync.
- **Open original**: open the channel on its platform.
- **Remove channel** (or **Remove playlist**): remove the channel and its videos from the Library. Nothing changes on YouTube.

## Watch, edit the title and remove a video

Click a video to watch it in the embedded player. For TikTok, Facebook and Instagram there is an extra line below, **Not playing? Watch on …**, because those platforms sometimes block embedded players. The viewer's top bar has **Open on YouTube** (or **Open original**), **Copy link**, **Copy to insert in a post**, **Edit title** and **Remove**. **Copy to insert in a post** copies the video link: pasting it into the block editor gives an Embed block.

**Edit title** helps most with TikTok, whose title comes from the video caption. **Remove** takes the video out of the Library; it is not deleted on the original platform.

## YouTube API key (optional)

Only administrators see the **YouTube API key** section in the **Add video link** dialog. With a key, a channel imports all its videos with durations. Create a key in Google Cloud Console, turn on YouTube Data API v3, paste it into the field and click **Save**; click **Remove key** to delete it. The key is stored encrypted. Once a key is set, the dialog shows **Key saved**.

## Use it with AI through MCP

Two abilities (prefix `blueky-site/`) let AI work with the Videos tab:

| Ability | What it does | Permission |
|---|---|---|
| `list-library-videos` | Lists videos, newest first (source, link, title, publish date, channel, duration, whether vertical), with the followed channels; takes `search` and `limit` | upload files |
| `add-library-video` | Adds videos, channels or playlists from a `urls` list | edit other people's posts |

TikTok, Facebook and Instagram accounts cannot be added through an ability: connect them on the admin screen, see [Connect TikTok, Facebook, Instagram](thu-vien-hinh-anh-ket-noi-mang).

## Next steps

Put videos on a page with the [Media album](thu-vien-hinh-anh-album), or go back to the [Photo library](thu-vien-hinh-anh-anh).
