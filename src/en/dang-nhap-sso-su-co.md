---
title: Fix SSO login problems
nav_title: Fix SSO problems
description: The messages users can see when signing in to an app through Blueky SSO, the usual causes and how to fix each case.
---

This page collects the situations where sign-in fails and how to fix them. If you are unsure of the cause, open the **Blueky SSO** page first: the **To do** block often already points to what is missing (see [Let apps sign in with your site accounts](dang-nhap-sso-bat-dau)).

## "Single sign-on is turned off on this site."

Cause: **Let apps sign in** is not ticked, or FluentAuth is not installed.

1. Go to **Blueky → Settings → Blueky SSO**, section **Setup**.
2. Tick **Let apps sign in** and click **Save**.
3. If the **To do** block says **FluentAuth is required**, click **Install** and activate the plugin.

Check: try signing in from the app again.

## "We don't recognize this app. Go back to the app and try again."

Cause: the Client ID the app sent is not in the **Apps** table, perhaps because the app uses the wrong Client ID or the app was deleted.

1. Open the **Apps** table and compare the **Client ID** column with the value in the app's configuration.
2. Fix the Client ID in the app, or add the app again if it was deleted by mistake.

## "This app isn't set up to send you back to that address. Contact the app's owner."

Cause: the return address the app uses does not match a registered one. A single character of difference (a missing `/`, `http` instead of `https`, another domain) is enough for the site to refuse.

1. Click **Edit** on the app's row.
2. Add the exact return address the app uses to **Return address**, one per line.
3. Click **Save app**.

If the app's row shows **No return address**, that is the cause.

## "Sign-in problem" with a back button

This is the general error page: it tells users to go back to the app and try again, and to contact the site owner if it still fails. The button says "Back to" followed by the site name. Users should retry once; site owners should check the other sections on this page.

## Users are sent to the wrong sign-in page

Cause: the **Sign-in page** choice is not what you intended. Change it in **Setup** using the table in [Choose the sign-in page and the data apps get](dang-nhap-sso-thiet-lap). People opening the app inside Zalo, Facebook, Messenger, Instagram, TikTok or Line will not see Google even if you chose **Straight to Google**: Google blocks those browsers, so they are sent to the normal sign-in page.

## "You don't have permission to do this."

Cause: the account using the **Blueky SSO** page is not an administrator. Only someone allowed to manage site settings can open and change this page.

## The app sees the email but says it is not verified

Cause: the person has not signed in with Google or reset their password by email, and **Trust every email** is off. This is on purpose, to stop account takeovers. Read the risk before turning it on in [Choose the sign-in page and the data apps get](dang-nhap-sso-thiet-lap).

## A webhook shows an error

A code other than 2xx or the word "failed" next to the app means the app did not receive the event. Check that the webhook address is still right and that the app is running and answers with a 2xx code. The site resends in the next hourly sweep. Details in [Tell apps about changes with webhooks](dang-nhap-sso-webhook).

## Protocol errors in English

Errors defined by the OIDC standard (`error`, `error_description` such as `invalid_request` or `access_denied`) are returned straight to the app in English as the standard requires. They are meant for developers and are not shown to ordinary users.

## Getting more help

When you contact support, say which app (its name in the **Apps** table), the exact message the user saw, and what the **To do** block currently lists.
