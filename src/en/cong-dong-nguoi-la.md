---
title: Invite visitors to join and sign up
nav_title: Invite visitors
description: Set up invitations for logged-out visitors, new accounts that join spaces, courses and FluentCRM lists on their own, and a single login gate.
---

"Visitors" are people viewing the community without being logged in. Three blocks on the **Visitors and paid courses** tab of **Experience** invite them in, and the **Visitors and sign-up** tab of **Gamify** decides where new accounts go after they register.

## How to use it

::: steps
@step Turn on the Invite visitors cluster
Go to **Blueky › Community › Experience**, tab **Visitors and paid courses**, and switch on **Invite visitors**. Fill in **Sign-up page** and **Join button text** on the **General** tab, card **Name, color, main pages**.

@step Set the invitation content
In **Gamify**, tab **Visitors and sign-up**, section **Visitors in the portal**: **Preview comments** (how many first comments a visitor sees before the rest fades out), **Invite card title** (default "New to {community name}?") and **Invite card text**.

@step Send new accounts to the right place
Section **New accounts**: **New members join spaces** and **New members join courses** (IDs separated by commas), **FluentCRM lists** and **FluentCRM tags** (IDs). A tag can start a welcome email sequence.

@step Choose how people sign in
Section **Sign-in and embedded pages**: **Join popup (Blocksy)**, **Single sign-in gate**, **Lost password page**, **Fix theme menu links**. Click **Save**.
:::

## The blocks

| Block | What it does |
|:---|:---|
| Visitor invites (**Invite visitors**) | A Join button at the top of the page, an invite block under posts, a preview of a few comments, and an invite box when a visitor clicks like, reply or save |
| Sign-up and embedded pages | On theme pages: a Gmail button with instructions when opened inside Zalo or Facebook, a pinned button bar, and a header for visitors on embedded pages. New accounts join the spaces, courses and FluentCRM items you set |
| Focused About page | On the About page: visitors are not sent away (links become bold text), the host's name opens a short card with a Join button, and desktop collapses the sidebar |

## A single login gate

With **Single sign-in gate** on, `wp-login.php` and the password sign-up form both go to the community login page or the sign-up page. Administrators still sign in with a password at `wp-login.php?bk_wp=1`. **Fix theme menu links** turns the community login link in your menu into **Join** (visitors) or **Enter the community** (members).

::: caution FluentAuth for new accounts
Joining spaces, courses and FluentCRM runs when FluentAuth creates the account (the Google button) and the **Sign-up and embedded pages** block is on. Accounts created another way skip this step.
:::

## Next steps

Add a way to sell courses to visitors in [Paid courses](cong-dong-khoa-tra-phi), or see where they click most in [Journey](cong-dong-hanh-trinh).
