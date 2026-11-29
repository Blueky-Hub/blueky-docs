---
title: Let apps sign in with your site accounts
nav_title: Get started
description: Follow the To do block in Blueky SSO to install FluentAuth, turn on single sign-on, add your first app and check that the app can sign people in.
---

The **Blueky SSO** page comes with a list of what is still missing. Finish that list and your app can sign people in; it usually takes about ten minutes if you already have the app's address.

## Open the Blueky SSO page

Go to **Blueky → Settings** and click the **Blueky SSO** card. At the top is a short description and, if anything is left to do, the **To do before apps can sign in (number)** block. Each item has a name, one line explaining the fix and usually a button that does it. When everything is done, the block disappears.

## How to use it

::: steps
@step Install FluentAuth
If the block says **FluentAuth is required**, click **Install**, then install and activate the FluentAuth plugin. Until then SSO stays paused.

@step Turn on single sign-on
If the block says **Single sign-on is off**, click **Turn on** to jump to **Setup**, tick **Let apps sign in** and click **Save**. Details in [Choose the sign-in page and the data apps get](dang-nhap-sso-thiet-lap).

@step Add your first app
Click **Add app** (or use the **New app** form if there is no app yet). Enter **Name** and **Return address**, choose **Who can sign in** and **App type**, then click **Add app**. Each field is explained in [Add and manage the apps that can sign in](dang-nhap-sso-ung-dung).

@step Save the secret
For a **Server** app, the site shows the app's secret right after you add it, with the label **shown only once**. Click **Copy** and store it somewhere safe for the app before you leave the page.

@step Give the addresses to the app
Copy **Discovery**, **JWKS** and the **Client ID** from the **Connection** block and the app list, and hand them to whoever wires up the app. See [Connection addresses and the signing key](dang-nhap-sso-ket-noi).
:::

## The items in the To do block

| Item shown | What it means | How to fix |
|---|---|---|
| FluentAuth is required | FluentAuth is missing, so Google sign-in and email checks cannot run | **Install** button |
| Google sign-in is off | You chose **Straight to Google** as the sign-in page but Google is off in FluentAuth; people go to the normal sign-in page meanwhile | **FluentAuth** button, then turn Google on |
| Single sign-on is off | Apps cannot sign anyone in | **Turn on** button |
| No signing key | PHP on the server cannot make a key | Ask your host to enable OpenSSL; no button |
| Plain permalinks | Apps cannot find the sign-in addresses | **Permalinks** button, pick any option except Plain |
| No HTTPS | Apps only trust a sign-in server on https | **Site address** button, change it to `https://` |
| Sign-in page missing | You chose **Other page** but left its address empty | **Set it** button |
| No app has a return address / No app yet | Nothing can sign in yet | **Add app** button |

::: tip Test sites on your computer
When the site runs on `localhost`, `127.0.0.1` or a domain ending in `.test`, `.local` or `.localhost`, the **No HTTPS** item is not reported.
:::

## Check that an app can sign in

Open the app and click sign in. If everything is right you are sent to the site, sign in (or go straight through if you already are) and come back to the app with your name. If you get an error page or land in the wrong place, see [Fix SSO login problems](dang-nhap-sso-su-co).

## Next steps

Choose which roles may enter and what data goes along in [Add and manage the apps that can sign in](dang-nhap-sso-ung-dung), or review the whole picture in [What SSO login is and where to start](dang-nhap-sso-tong-quan).
