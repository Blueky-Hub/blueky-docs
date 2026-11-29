---
title: Tell apps about changes with webhooks
nav_title: Webhooks
description: Set a webhook address on a Server app so the site tells it at once when a member changes role, space, course or profile, is blocked or deleted, and test it.
---

A webhook is the site calling your app by itself when something changes, so the app updates right away instead of waiting for the next sign-in. For example, when a member is blocked, the app can end their session within seconds.

## When the site sends

The site only sends for people who have signed in to that app before. There are four kinds of events:

| Event | When | Content |
|---|---|---|
| `updated` | A role, space, course or profile changes | The person's new data, using the scopes they gave the app last time |
| `blocked` | The person can no longer enter the app (blocked, awaiting approval, lost an allowed role) | No data; the site has already revoked their sign-in refresh for this app |
| `deleted` | The account is deleted | Only the user ID |
| `ping` | You click **Test webhook** | A test event |

The site only sends when the data really differs from last time. If the app answers with a 2xx code, that is done; on failure, the hourly sweep sends it again. Changes with no signal of their own (for example a role change inside a space) are also caught by that sweep, 300 people per run in rotation.

## How to use it

::: steps
@step Enter the webhook address
In the **Add app** or **Edit** form, fill **Webhook** with the `https://` address where the app receives events, for example `https://app.example.com/api/sso-webhook`. Only **Server** apps can use it.

@step Save
Click **Save app**. An invalid address is left empty and the site says "Saved, but the webhook address is not valid (use https://…) and was left empty."

@step Send a test
On the app's row, click **Test webhook**. The site says "Test event sent. The result is in the app list." and shows the result code next to the app, for example "200 · 1 minute ago". Red or the word "failed" means the app did not receive it.

@step Handle the events in the app
Ask the developer to check the signature and handle each event type, as described below.
:::

## For developers

Each delivery is a POST request with `Content-Type: application/jwt`, whose body is a JWT signed RS256 with the key in JWKS. The header has `typ: bk-event+jwt`; the claims are `iss`, `aud` (the app's Client ID), `iat`, `exp` (5 minutes), `jti`, `sub`, `event` and, for `updated`, `user`.

The app should verify the signature against JWKS, check `aud`, check that `typ` is exactly `bk-event+jwt` (so a sign-in token is never mistaken for an event), ignore a `jti` it has already seen to stop replays, and key records by `sub`, not by email.

::: note Internal addresses
Webhooks to public addresses go through a check that blocks internal network addresses. `http://localhost` is for development only.
:::

The latest delivery result for each app is shown in the **Apps** table described in [Add and manage the apps that can sign in](dang-nhap-sso-ung-dung).

## Next steps

See what sits inside `user` in [What data apps receive when someone signs in](dang-nhap-sso-du-lieu-app), or go back to [Connection addresses and the signing key](dang-nhap-sso-ket-noi) to get the JWKS address.
