---
title: Add and manage the apps that can sign in
nav_title: Manage apps
description: Add an app, enter its return address, choose who can sign in and the app type, get the secret, make a new one or delete the app in Blueky SSO.
---

Every app you want to sign in with your site accounts must be registered once in the **Apps** section of the **Blueky SSO** page. The site only sends people back to addresses you have registered.

## The Apps table

The **Apps** section lists every app you added. Each row shows:

| Column or label | Meaning |
|---|---|
| **App** | The app name, its type (**Server** or **Browser (PKCE)**) and its return addresses. With no address yet it shows **No return address** |
| **Client ID** | The app's identifier (starts with `bk_`), with a **Copy** button |
| **Who can sign in** | The roles allowed in, or **Everyone** when no role is picked |
| Webhook | If the app has a webhook address: the address and the result of the last delivery, for example "200 · 3 minutes ago" or "failed" |

At the end of each row are **Edit**, **Test webhook** (only with a webhook), **New secret** (only **Server** apps) and **Delete**.

## How to use it

::: steps
@step Open the form
Click **Add app** at the top of **Apps**. With no app yet, the **New app** form is already open. To change an existing app, click **Edit** on its row.

@step Enter the name and return address
Fill in **Name** (for example "Member app") and **Return address**: where the app receives people after they sign in (technically a callback or redirect URI). One per line, matching exactly what the app uses.

@step Choose who can sign in
Tick the WordPress roles that may enter the app. Ticking no role means everyone with an account can.

@step Choose the app type
Pick **Server** if the app has somewhere to keep a secret (a backend, a Cloudflare Worker). Pick **Browser** if it runs entirely in the browser or is a phone app that cannot keep a secret.

@step Save
Click **Add app** (or **Save app** when editing). For a new **Server** app the site shows the secret once.
:::

## Fields in the form

| Field | How to fill it | Notes |
|---|---|---|
| **Name** | A name you will recognize | Only you see it |
| **Return address** | One address per line | Only `https`; `http` is accepted only for `localhost` while developing. You can add the local test address next to the real one |
| **Webhook** | Optional | **Server** apps only; see [Tell apps about changes with webhooks](dang-nhap-sso-webhook). An invalid address is left empty and the site says "Saved, but the webhook address is not valid" |
| **Who can sign in** | Pick roles | The app always receives the signed-in person's roles |
| **App type** | **Server** or **Browser** | Switching to **Browser** removes the app's secret and webhook |

## Secrets and app types

A **Server** app has a secret, like the app's password. The site only keeps a scrambled copy, so you cannot view it again: if you lose it, click **New secret** to make another. The old one stops working at once, so update the app before more people sign in.

A **Browser** app has no secret. It uses PKCE instead, a protection the app creates for each sign-in; sign-in libraries normally handle it for you.

::: caution The secret is shown only once
After you leave the page you cannot see the secret again. Store it in the app's safe place (for example a Worker secret) as soon as you see it.
:::

## Delete an app

Click **Delete** and confirm "Delete this app? It can no longer sign anyone in." The app stops signing people in immediately; user accounts on the site are not affected.

## Next steps

Set the options shared by all apps in [Choose the sign-in page and the data apps get](dang-nhap-sso-thiet-lap). To see what an app receives, read [What data apps receive when someone signs in](dang-nhap-sso-du-lieu-app).
