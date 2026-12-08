---
title: Connect TikTok, Facebook and Instagram to the Library
nav_title: Connect social networks
description: Let the site read your own videos and Reels on TikTok, Facebook and Instagram through developer apps, so the Videos tab updates by itself.
---

TikTok, Facebook and Instagram have no public video list like YouTube. For the **Videos** tab to fetch your videos and Reels, you sign in once and give the site permission to read. This is for administrators only and only for accounts you own or manage.

## Before you start

- Your site runs on https.
- Each platform needs a developer app of your own.
  - **TikTok**: create an app at developers.tiktok.com with Login Kit and Display API, with the `user.info.basic` and `video.list` scopes.
  - **Meta**: create an app at developers.facebook.com with Facebook Login, with the `pages_show_list`, `pages_read_engagement`, `instagram_basic` and `business_management` permissions.
- Instagram must be a business or creator account linked to a Facebook Page.

## How to connect

::: steps
@step Open the Add video link dialog
On the **Videos** tab click **Add video link**. Scroll to the **Connect accounts** box.

@step Enter the app keys
Open **App keys**. For TikTok fill in **Client key** and **Client secret**; for Meta fill in **App ID** and **App secret**. Paste the **Redirect URI** shown in each box into your app's settings on the developer site. Click **Save**. Leaving a secret field empty keeps the saved secret.

@step Click connect
Click **Connect TikTok** or **Connect Facebook & Instagram**. If the keys are missing, Blueky says **Enter the app keys first (App keys below).**

@step Sign in and allow
You are sent to the platform's sign-in page. One Meta sign-in adds every Page you manage plus the Instagram account linked to each Page.

@step Check the result
Back in the Library, the message **Connected n account(s), added m video(s).** appears. Each account becomes a filter chip in the Videos tab.
:::

## After connecting

Videos and Reels from the account are synced regularly on the same schedule as YouTube channels. Click the three dots next to the account chip to **Sync now** or remove the account, as with a YouTube channel (see the [Video library](thu-vien-hinh-anh-video)). Access tokens are stored encrypted, and TikTok and Instagram cover images (which expire) are downloaded to your site.

## When something goes wrong

| Message | What to do |
|---|---|
| Connection expired. Try again. | Start the connection again from the beginning |
| Connection was cancelled. | You cancelled on the platform's page; connect again if you want to |
| TikTok login expired. Connect again. | Click **Connect TikTok** to grant access again |
| No Facebook Page found for this account. | Use a Facebook account that manages at least one Page |
| The service returned an error (HTTP n). Try again later. | Wait a few minutes and try again |

If it still fails, check that the Redirect URI is pasted correctly in the app and that the app has all the permissions listed under "Before you start".

## Next steps

See the videos that arrived in the [Video library](thu-vien-hinh-anh-video), or go back to the group [overview](thu-vien-hinh-anh-tong-quan).
