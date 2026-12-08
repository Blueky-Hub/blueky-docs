---
title: Export and import Blueky settings
nav_title: Export and import
description: Download the settings of Blueky and its addons into one JSON file, review it, import it on another site, undo the last import and see what does not travel.
---

The **Tools** page copies the settings of Blueky and its addons to another site in one file, so you can build a new site fast without configuring every place again. It sits at the bottom of the left column of the Settings page and in the **System & advanced** group.

## Export settings

::: steps
@step Open Tools
Go to **Settings → Advanced → Tools**, the **Export settings** card.

@step Pick plugins
Each installed Blueky plugin and addon is a checkbox with its version. The line **Blueky Master (Brand Profile, WebP, video channels)** includes the brand profile. Everything is ticked by default.

@step Download the file
Click **Download JSON**.
:::

::: caution Not in the file
The file does not contain the License Key, API keys, bank account, logs, and IDs that only exist on this site (pages, users, spaces). Enter the new site's key [separately](cai-dat-he-thong-ma-ban-quyen) and add AI keys in [AI settings](cai-dat-he-thong-cai-dat-ai).
:::

## Import settings

::: steps
@step Upload the file
In the **Import settings** card choose a **Settings file (.json)** exported from another Blueky site and click **Read file**. The file can be at most 4 MB.

@step Review before import
Blueky shows the source ("From … exported …") and each plugin in the file. A plugin not installed on this site has the label **Not installed here**; one with nothing to import has **Nothing to import**. Install the missing addons from the [Add-on store](cai-dat-he-thong-addon) first, then upload the file again to import their settings too.

@step Import the selected
Pick at least one plugin, click **Import selected** and confirm replacing the settings. Click **Cancel** to drop it.
:::

## Undo

After an import the page shows "Last import: …" with an **Undo** button. Click it to put the settings back as they were before the latest import. You can undo once.

## Troubleshooting

| You see | What to do |
|---|---|
| "This is not a Blueky settings file." | Use a file exported from **Tools**. |
| "The file is larger than 4 MB." | Export fewer plugins. |
| "The file is not valid JSON." | Do not edit the file by hand; export again. |
| "Choose a .json file first." | Choose a file, then click **Read file**. |
| "Pick at least one plugin." | Tick a plugin before importing. |
| "The uploaded file expired. Upload it again." | Upload the file again from the start. |

On success you see "Imported settings of n plugin(s)."

## Next steps

::: cards 2
- [](cai-dat-he-thong-thiet-yeu-truoc-seo) {list-checks} — Check the site info after importing
- [](cai-dat-he-thong-tong-quan) {settings} — Back to the Settings page
:::
