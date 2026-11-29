---
title: Superadmin protection for the Blueky plugin
nav_title: Superadmin protection
description: Why only a Blueky superadmin can change superadmin accounts and deactivate, delete or update the Blueky plugin, and what to do when you see a block message.
---

Blueky has a protection layer that runs in the background so the plugin and the accounts that manage it cannot be changed by mistake or abused. It has no settings screen; you meet it only when an action is blocked with a message. Knowing it helps you see that the block is intended, not a bug.

## What the protection does

A **Blueky superadmin** is an administrator account whose username and email both match the list that was granted. People who are not on that list, including other administrators:

- cannot edit, delete, change the role of, or change the email or username of a superadmin account (that account's row in the Users list cannot be ticked and shows a lock icon);
- cannot register, create or edit another account into a username or email reserved for a superadmin;
- cannot deactivate, delete, update, overwrite the package of or edit the files of the Blueky plugin and its addons.

Other administrators still use the content, brand and settings screens of Blueky as usual. Only the Add-on store, Blueky Add-ons, Updates and License Key pages are shown to a Blueky superadmin alone.

## Messages you may see

| Message | What it means |
|---|---|
| Only a Blueky superadmin can do this. | You tried something only a superadmin may do (for example editing the Blueky plugin files). |
| Only a Blueky superadmin can install or update Blueky plugins. | Installing or updating a Blueky package is blocked for your account. |
| A Blueky superadmin account can only be deleted by a Blueky superadmin. | You tried to delete a protected account. |
| This username or email is reserved for a Blueky superadmin. | You typed a name or email that is reserved. Pick another. |

## What to do

::: steps
@step Check what you need
To update the Blueky plugin, use the **Updates** page in Blueky with a superadmin account. Everything else on your site works as normal.

@step Ask a superadmin
If you own the site but are not on the list, ask the person who manages Blueky for you to do it.

@step Contact support
To get an account added to the list, send a request through **Get help** (at the end of the Settings column).
:::

## Good to know

- The protection lives in the `mu-plugins` folder, so it keeps running when the Blueky plugin is deactivated or deleted, and Blueky updates it along with the plugin.
- Commands run from the server (WP-CLI) and scheduled tasks (cron) are not blocked, because anyone with server access can already get past every plugin.
- Whoever manages the hosting can change the list with the `BLUEKY_SUPERADMINS` constant in `wp-config.php`, or remove this layer by setting `BLUEKY_GUARD` to `false` and deleting the file in `mu-plugins`. Do this only if you understand the consequences.

## Next steps

Updates and the License Key are covered in [Install](cai-dat). The other background jobs are in [What Blueky does in the background](cong-cu-trang-web-chay-ngam). More in the [Overview of Blueky site tools](cong-cu-trang-web-tong-quan).
