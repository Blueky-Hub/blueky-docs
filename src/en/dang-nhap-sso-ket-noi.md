---
title: Connection addresses and the signing key
nav_title: Connection endpoints
description: Blueky SSO's Discovery, Issuer, JWKS, Client ID, secret and signing key explained in plain words, so site owners and developers can wire up an app fast.
---

The **Connection** block on the **Blueky SSO** page is for whoever wires up the app. The site owner only needs to copy the addresses from here and hand them to the developer. This page explains each technical term so both sides understand each other.

## The terms

Blueky SSO uses the OpenID Connect standard (OIDC for short), the sign-in standard that most sign-in libraries already understand. A library needs only three things: the Discovery address, the Client ID and the secret.

| Term | Plain meaning | Where to find it |
|---|---|---|
| **Discovery** | A "self-introduction" address for the site. Libraries read it to learn every other address (sign in, get tokens, keys) | **Connection** block, with a **Copy** button. Looks like `https://your-site/.well-known/openid-configuration` |
| **Issuer** | The name of the place that issues the sign-in passes, which is the site's root address | Shown in the **?** icon of the **Connection** block |
| **JWKS** | A public place holding the keys an app uses to check a sign-in pass really came from the site and is not forged | **Connection** block, with a **Copy** button |
| **Client ID** | The code that identifies one app | **Client ID** column of the **Apps** table |
| **Secret** | The password of a **Server** app | Shown once when you add the app or click **New secret** |
| **PKCE** | A protection for **Browser** apps, which cannot keep a secret | The library does it for you |
| **Signing key** | The key the site uses to sign sign-in passes | The "Signing key … · date" line in the **Connection** block |

## How to wire up an app

::: steps
@step Add the app on the site
Follow [Add and manage the apps that can sign in](dang-nhap-sso-ung-dung) to get a Client ID and, for a **Server** app, a secret.

@step Configure the app's sign-in library
Paste the **Discovery** address, the **Client ID** and the secret into the OIDC library the app uses. The return address in the app must match the one registered on the site.

@step Ask for the full data scope
When signing in, the app requests the scopes `openid profile email roles`. See what each scope returns in [What data apps receive when someone signs in](dang-nhap-sso-du-lieu-app).

@step Check sign-in passes with JWKS
The app checks the pass's signature using the **JWKS** address, so it never has to call WordPress on every use.
:::

## The signing key

The "Signing key" line shows the ID and creation date of the current key. The **Change key** button creates a new one; the site asks "Change the signing key?" and says "Signing key changed." when done. The old key keeps working until passes signed with it expire, so people already signed in are not kicked out. Apps that cache the key must fetch JWKS again.

The key is created automatically the first time using PHP's OpenSSL. If the server cannot create one, the **To do** block shows **No signing key**.

## Lifetimes and endpoints

| Item | Value |
|---|---|
| Temporary sign-in code | Single use, lives 120 seconds |
| Sign-in token | Lives 1 hour |
| Sign-in refresh | Only when the app asks for `offline_access`; lives 30 days and each use is replaced by a new one |
| Repeated failures | More than 30 failed token requests from one IP within 5 minutes get a 429 (with `Retry-After`) until the 5 minutes pass; successful requests are not counted |
| Sign out | `/wp-json/blueky-sso/v1/logout`: signs out of WordPress only when the app presents the identity token of the person currently signed in |

The main addresses sit under `/wp-json/blueky-sso/v1/` (authorize, token, userinfo, jwks) and Discovery at `/.well-known/openid-configuration`; OIDC libraries read them all from Discovery.

::: caution Page caches and Cloudflare
If the site sits behind a page cache or Cloudflare, exclude `/wp-json/blueky-sso/` and `/.well-known/openid-configuration` from caching. The site already sends no-cache instructions, except JWKS, which may be cached for 1 hour.
:::

## Exporting and erasing personal data

SSO data kept per account (the apps someone signed in to, refresh tokens) appears under **Blueky SSO** in the WordPress **Export Personal Data** and **Erase Personal Data** tools. Erasing also revokes that person's live tokens, so they are signed out of every app.

## Next steps

Read [What data apps receive when someone signs in](dang-nhap-sso-du-lieu-app) to see what the app gets, and [webhooks](dang-nhap-sso-webhook) so apps sync when data changes.
