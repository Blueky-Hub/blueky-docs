---
title: What data apps receive when someone signs in
nav_title: Data apps receive
description: The full list of fields Blueky SSO sends an app per scope, where each comes from, when it is included and what is never sent.
---

When someone signs in to an app, the app receives exactly the fields below and nothing more. This page is for site owners who want to know what apps see, and for developers who need to look up a field name.

## Scopes decide the data

A scope is a group of permissions the app asks for at sign-in. The site only sends what the app asked for and what you switched on in [Choose the sign-in page and the data apps get](dang-nhap-sso-thiet-lap).

| Scope | The app receives |
|---|---|
| `openid` | `sub`: the WordPress account ID as a string |
| `profile` | Name, username, picture; plus the community profile if **Profile** is on |
| `email` | Email and a flag for whether it is verified |
| `roles` | WordPress roles; plus spaces, courses and tags if switched on |
| `offline_access` | Lets the app refresh the sign-in (30 days) without asking the person to sign in again |

## The fields

| Field | Content | Condition |
|---|---|---|
| `sub` | The WordPress account ID, for example `"42"`. Use it as the user key, not the email | Always |
| `name` | Community display name; otherwise the WordPress name | `profile` |
| `preferred_username` | WordPress username | `profile` |
| `picture` | Community avatar; otherwise the Gravatar image | `profile` |
| `email` | The WordPress account email | `email` |
| `email_verified` | `true` if the person signed in with Google or reset their password by email using that exact address, or if you turned on **Trust every email** | `email` |
| `roles` | List of WordPress roles | `roles` |
| `spaces` | The spaces the person belongs to and their role in each (`member`, `moderator`, `admin`); only active, unexpired members of published spaces | `roles` and **Spaces** on |
| `courses` | The courses they are enrolled in and their role | `roles` and **Courses** on |
| `tags` | FluentCRM tags of the contact linked to the account | `roles`, **FluentCRM tags** on, FluentCRM active |
| `community` | Username, profile link, bio, verified mark, points, level, badges, community role | `profile` and **Profile** on |

`community.level` is `null` if the site has not turned on FluentCommunity's leaderboard.

## What is never sent

Passwords, phone numbers, addresses, orders, messages, posts and activity of the user are not part of the data sent to apps.

## Where the app gets the data

The data is in the identity token, at the `userinfo` address and in `updated` webhook events. The access token carries only `sub`, `roles`, `spaces`, `courses` and `tags`, so an app that checks its signature with JWKS knows the roles without asking the site again.

::: tip Why email_verified is not always true
Apps often link accounts by verified email. If the site said "verified" for an email nobody checked, a stranger could sign up with a victim's email and take over the victim's account in the app. See **Trust every email** in [Choose the sign-in page and the data apps get](dang-nhap-sso-thiet-lap).
:::

## When a user's access changes

Changing a password, or changing or removing a role, revokes all of that person's sign-in refreshes; the access token already in use lives at most 1 hour more. To let apps know at once, use [webhooks](dang-nhap-sso-webhook).

## Next steps

See [Connection addresses and the signing key](dang-nhap-sso-ket-noi) to wire up an app, or [Add and manage the apps that can sign in](dang-nhap-sso-ung-dung) to choose who may enter.
