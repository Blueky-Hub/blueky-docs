---
title: Get started with Blueky Community
nav_title: Get started
description: Check the requirements, open the Community page in Blueky, turn on your first block in Experience, then preview the portal with View as.
---

Follow these steps to get the addon running on your community portal and see results right away. It takes about ten minutes.

## Before you start

::: note Requirements
FluentCommunity is installed. The Blueky plugin has a valid License Key: enter it in Blueky → License Key, then install the addon in Blueky → Addon store. Without a key the addon asks for a License Key and cannot be activated.
:::

Some parts need more plugins: levels need FluentCommunity Pro (with Leaderboard turned on in the portal settings); Buy now and subscription plans need Blueky Lite. The full list is in the [Community overview](cong-dong-tong-quan).

## Steps

::: steps
@step Open the Community menu
Go to **Blueky › Community**. It has the pages **Experience**, **Gamify**, **Journey**, **Member tags**, **Shortcodes** and **Portal settings**.

@step Fill in name, color and main pages
Open **Experience**, tab **General**, card **Name, color, main pages**. Fill in **Community name**, **Accent color**, **About page**, **Help page** and **Sign-up page**. Leave a field empty and the addon uses a default (the name from the portal settings, the color from the portal link color).

@step Turn on a few blocks
On each tab, switch on the blocks you want. Click **Customize** under a switch to turn individual blocks on and fill in their text and links. Click **Save**.

@step Preview the portal
Open the community, click the Blueky logo at the bottom of the sidebar (administrators only), and choose **Member** or **Visitor**. The **Viewing as** bar appears at the bottom of the screen. Details in [View as](cong-dong-xem-nhu).
:::

## Campaign links still open the portal

When the portal sits at the site root (portal slug empty), FluentCommunity normally ignores a root URL that carries unknown parameters such as `?utm_source=`, `?fbclid=` or `?ref=`. The addon declares the common tracking parameters, and every WordPress parameter that WordPress does not use, as valid, so links from ads, emails and referrals still open the portal. The parameters stay in the URL, so Google Analytics, Pixel and FluentCRM can still read the source. URLs with a real WordPress parameter (such as `?s=` for search) are still handled by WordPress as before.

## Done for you, nothing to turn on

- **The Blueky logo at the bottom of the sidebar** replaces the WordPress button (administrators only); clicking it opens the View as menu and a **Back to admin** link.
- **The Blueky Inter font** for the portal and its login and sign-up pages, self-hosted so your theme does not need a font.
- **Featured products in the Brand profile** now include published courses and communities (spaces), except secret spaces (needs Blueky 0.2.53 or later).

## Next steps

Pick interface blocks in [Experience](cong-dong-trai-nghiem), or set level rules in [Gamify and levels](cong-dong-cap-do).
