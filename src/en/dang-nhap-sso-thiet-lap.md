---
title: Choose the sign-in page and the data apps get
nav_title: Sign-in page
description: Turn single sign-on on or off, decide whether to trust every email, pick the sign-in page and choose which community data is sent to apps in Setup.
---

The **Setup** section of the **Blueky SSO** page holds the choices shared by every app. After changing anything, click **Save** at the bottom of the section.

## How to use it

::: steps
@step Turn it on or off
Tick **Let apps sign in** so apps can sign people in. Untick it to pause everything: apps then show "Single sign-on is turned off on this site."

@step Decide whether to trust every email
Leave **Trust every email** unticked unless you are sure about the condition explained below.

@step Pick the sign-in page
In **Sign-in page**, choose where people who are not signed in are sent. With **Other page**, also enter an address.

@step Choose the community data
If the site has FluentCommunity, tick or untick each kind of data sent to apps. Then click **Save**.
:::

## Trust every email

Many apps link two accounts automatically when they see the same verified email. So the site only reports an email as "verified" when the person really proved it: signed in with Google, or reset their password by email, using the address currently on the account. If they change the email, the verified mark is lost.

**Trust every email** skips that proof: every email is reported as verified.

::: danger Tick only if every way to sign up checks the email
If the site has any sign-up route that does not check emails, a stranger can sign up with someone else's email and take over that person's account in the app. If you are not sure, leave it off.
:::

## Sign-in page

People who are not signed in are sent to this page, then come back to the app when done.

| Choice | What users see |
|---|---|
| **Automatic (community)** or **Automatic (WordPress)** | The FluentCommunity portal if the site has one, otherwise the WordPress sign-in page |
| **Straight to Google** | Skips the sign-in page and goes straight to Google through FluentAuth. Only offered when FluentAuth is active |
| **Community** | The community portal's sign-in page (only offered when FluentCommunity is active) |
| **WordPress** | The WordPress sign-in page |
| **Other page** | A page on your own site, entered in the address box; for example `/dang-nhap/` |

With **Straight to Google**: inside the built-in browsers of Zalo, Facebook, Messenger, Instagram, TikTok or Line, Google blocks sign-in, so users are sent to the automatic sign-in page instead of Google. If FluentAuth has Google turned off, the **To do** block shows **Google sign-in is off**.

Only addresses on the same site are accepted. The **?** icon next to the label shows the address currently in use.

## Community data for apps

This section only appears when FluentCommunity is active. Everything is on by default on new sites; untick to stop sending.

| Choice | Sent to the app |
|---|---|
| **Spaces** | The spaces the user belongs to and their role in each |
| **Courses** | The courses they are enrolled in |
| **Profile** | Community username, profile link, bio, points, level, badges, community role |
| **FluentCRM tags** | Tags of the contact linked to the account; only shown when FluentCRM is active |
| **Block banned members** | People blocked or awaiting approval in the community cannot sign in to apps |

Expired memberships are left out. Spaces, courses and tags travel with the app's `roles` scope; the profile travels with `profile`. The full table is in [What data apps receive when someone signs in](dang-nhap-sso-du-lieu-app).

## Next steps

Add apps in [Add and manage the apps that can sign in](dang-nhap-sso-ung-dung), then tell them when data changes with [webhooks](dang-nhap-sso-webhook).
