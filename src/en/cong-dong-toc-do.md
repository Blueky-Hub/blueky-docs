---
title: Speed and fixes for the community portal
nav_title: Speed and fixes
description: Four blocks that make the portal load lighter and fix errors when the community sits in a subfolder, from the video player to translations and Messages.
---

The **Speed and fixes** cluster on the **General** tab of **Experience** has four blocks. They do not change how the portal looks; they make pages lighter or fix path errors. Switch on the whole cluster, or click **Customize** to pick just a few blocks.

## The blocks

| Block | What it does |
|:---|:---|
| Messages and push path fix | When the community sits in a subfolder: instant Messages stop returning error 403 and push notifications find the right receiver file |
| Video player on demand | The video player (about 1.2 MB) loads only when the page has a video. Lesson and course pages still load it up front as before |
| Load blocks per page | Event box, Compact calendar, Formatting bar, Readable lessons and Readable leaderboard load only when the page needs them (about 125 KB) |
| Cached portal translations | The portal translations (about 190 KB) load once and the browser keeps them, instead of sitting in every page |

## How to use it

::: steps
@step Open the cluster
Go to **Experience**, tab **General**, cluster **Speed and fixes**.

@step Switch it on
Switch on the shared switch to turn on all four blocks, or click **Customize** and choose one by one.

@step Save and reload the portal
Click **Save**, open the portal and check that lessons, Calendar and Messages still work.
:::

## Good to know

- **Prebuilt files**: the blocks you turn on are merged into one JavaScript file and one CSS file in the `uploads/blueky-community` folder. If the site cannot write to uploads, the addon loads each file separately, which is slower but still works.
- **Portal translations**: if the translation file cannot load, the interface shows English instead of breaking.
- **Font**: the portal uses the self-hosted Blueky Inter font (about 58 KB instead of 319 KB), with nothing to turn on.

::: tip Turn off when in doubt
If a lesson or Calendar page acts oddly after you turn something on, turn off **Load blocks per page** first and reload the portal to compare.
:::

## Next steps

See the other interface blocks in [Experience](cong-dong-trai-nghiem), or check the portal with [View as](cong-dong-xem-nhu).
