---
title: Members: invite people, change roles, remove access
nav_title: Members
description: Manage who can sign in to your site: see the list, add new users, change roles, remove access and pick the lowest role that does the job.
---

The **Members** page shows who can sign in to your site's admin and what each person may do. It is WordPress's user list, opened inside the Blueky frame; it is not the member list of the community portal.

## How to use it

Open **Settings**, the **Account & members** group, then choose **Members**. This item only shows for people allowed to see the user list.

::: steps
@step See who has access
The table lists every user with their role.

@step Invite someone
Click **Add New** on the top bar to create a user; WordPress emails them a login link.

@step Change a role
Select one or more users, choose the new role in the role box above the table, then click **Change**.

@step Remove access
Hover a user and click **Delete**. You choose who inherits their posts.
:::

::: caution Fewer administrators is safer
Every administrator is a way in for attackers if their password leaks. Give the highest role only to the site owner.
:::

## Adding or editing a user

The add and edit user screens also have a **Quick guide** box.

| Field | What it does |
|---|---|
| Name and email | The email receives the login link and notifications |
| Role | Pick the lowest role that does the job: **Editor** for people who write content, **Administrator** only for owners |
| The button at the bottom | Adds the new user or updates the user you are editing |

## Superadmin and other roles

Blueky has its own permission called **Superadmin**, above a regular administrator. Only a Superadmin manages addons, modules, updates and the License Key, so the user block at the bottom of the sidebar says **Superadmin** instead of the role name. People without this permission can still use the rest of Blueky but do not see those items. Only a Superadmin can edit, delete or change the role of a Superadmin account; anyone else who tries sees the message **Only a Blueky superadmin can do this.**

## Extra columns in the list

When the **WordPress clean-up** module turns on the matching options, the table gets the columns **Last login** and **Registered**, and you can sort by them. They help you find accounts that have not been used for a long time so you can remove their access.

## Check it is right

Go back to the list and look at the role column for the person you just changed. A new user gets an email with a login link.

## Next steps

Edit your own account in [Your profile](lam-quen-blueky-ho-so-cua-ban), or see the other entries on [the Settings page](lam-quen-blueky-trang-cai-dat).
