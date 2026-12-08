---
title: Enter and manage your License Key
nav_title: License Key
description: Paste your License Key to get updates and install addons, check the connection, remove the key when you change domain and fix a rejected key.
---

The License Key unlocks signed updates and lets the site install addons from the Add-on store. Blueky issues one key per website address; one key covers Blueky and every addon the key includes.

## Enter the key for the first time

Open **Settings → Advanced → License Key** (pick it in the select at the top of the page). With no key a "!" shows next to **Settings** on the sidebar, and the **To do** box on the [Dashboard](lam-quen-blueky-man-tong-quan) has an **Add License Key** button too.

::: steps
@step Get your key
Blueky issues the key for your website address. No key yet? Contact Blueky.

@step Paste and save
Paste the key into the **License Key** field (a **Show** button lets you check what you typed) and click **Save License Key**.

@step Go to the next step
Blueky says "Key saved. Next: install the add-ons your key includes." with an **Open the Add-on store** button.
:::

## The rows on the page

| Row | What it means |
|---|---|
| **License Key** | The input. Once a key exists the field shows only its last 4 characters; leave it empty to keep the current key. |
| **Protection** | **Encrypted in the database**: stored encrypted, works only on this domain. **Not encrypted**: it will be encrypted on the next admin page load (if the server lacks PHP sodium, ask your host to enable it). **Cannot be decrypted**: the salts in wp-config.php changed, paste the key again. **Kept in wp-config.php**: the key is set by the `BLUEKY_SITE_KEY` constant and the field is hidden. |
| **Connection** | State with the update server: **Connected.**, **Checking…**, or the reason it was refused. |

## Remove the key when you move the site

Click **Remove License Key** (shown once the site has a key) and confirm: updates will stop. The page says "License Key removed from this site." To move to a new domain, remove the key here, then ask Blueky for a key for the new address.

::: caution Addons stop when the key has a problem
An addon runs only while the Blueky server confirms the site's key for that addon. When the key is refused the addon pauses and administrators see an "… is paused" notice. If the site cannot reach the server, addons keep running for up to 14 days after the key was last accepted; right after an update to a version that checks keys, with no result yet, they run for up to 3 days while Blueky asks the server.
:::

## Troubleshooting

| You see | Cause and fix |
|---|---|
| "The key is invalid or revoked" | Paste it again from the email you received, or contact Blueky. |
| "This key belongs to another domain" | The key was issued for another domain; ask Blueky to add your site. |
| "Not included in this License Key" | The key does not cover that plugin. |
| "… is paused: enter your License Key in Blueky → License Key" | The site has no key; enter it. |
| "… is paused: the Blueky Master plugin is not active" | Activate the Blueky plugin first. |
| "the License Key could not be verified with the Blueky server" | Check the **Connection** row here and the [Updates](cai-dat-he-thong-cap-nhat) page. |

Any other error? [Send a request to Blueky](lam-quen-blueky-ho-tro).

## Next steps

::: cards 2
- [](cai-dat-he-thong-addon) {puzzle} — Install the addons your key includes
- [](cai-dat) {rocket} — The steps to install Blueky from scratch
:::
