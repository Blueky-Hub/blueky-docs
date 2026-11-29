---
title: What SSO login is and where to start
nav_title: Overview
description: Use your WordPress site's accounts to sign in to your own apps, with roles passed along. See what Blueky SSO does and which pages to read first.
---

Blueky SSO lets members sign in once on your WordPress site and then use the same account in your own apps, for example a member app, a course dashboard or a phone app. Your site is the only place accounts live, so apps do not need their own sign-up screens or stored passwords.

## How SSO works

SSO stands for single sign-on. From the user's side it goes like this:

1. The user clicks sign in inside your app.
2. The app sends them to your WordPress site. If they are not signed in yet, they see the site's sign-in page (or the community portal, or go straight to Google, depending on what you chose).
3. After signing in, they are sent back to the same app. The app receives their name, email and roles, never their password.

You (or the person building your web work) register each app on the site yourself, so users never see an "allow access" screen.

::: note FluentAuth required
Blueky SSO handles Google sign-in and email checks through the FluentAuth plugin (WordPress 6.5 or later). Until FluentAuth is installed, SSO stays paused and the settings page shows **FluentAuth is required** with an **Install** button.
:::

## When to use it

- You have one or more apps of your own (not WordPress pages) and want them to share one set of accounts.
- You want apps to know who the user is, their role, and which community spaces or courses they belong to.
- You want apps to update by themselves when a user's access changes, for example when they are blocked or their membership ends.

If you only have a WordPress site and no outside apps, you do not need this addon.

## Where to start

The settings page is under **Blueky → Settings**, on the **Blueky SSO** card. The addon has no entry of its own in the sidebar. The pages below are the quickest reading order.

::: cards 2
- [](dang-nhap-sso-bat-dau) {rocket} — Work through the **To do** block so an app can sign in for the first time.
- [](dang-nhap-sso-ung-dung) {users} — Add apps, return addresses, who can sign in, secrets.
- [](dang-nhap-sso-thiet-lap) {settings} — The on/off switch, the sign-in page, community data.
- [](dang-nhap-sso-ket-noi) {link} — Addresses a developer pastes into the app, the signing key.
- [](dang-nhap-sso-du-lieu-app) {list} — The fields apps receive and when they are included.
- [](dang-nhap-sso-webhook) {bell} — Tell apps when a member changes role, is blocked or is deleted.
- [](dang-nhap-sso-su-co) {wrench} — Messages users see and how to fix them.
:::

## Who does what

The site owner does the work on the admin page: turn SSO on, pick the sign-in page, add apps, choose roles. Wiring up the app (pasting addresses, storing the secret, checking tokens) is usually done by the app's developer. [Connection addresses and the signing key](dang-nhap-sso-ket-noi) explains each technical term in plain words so both sides can talk to each other.
