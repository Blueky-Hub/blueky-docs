---
title: Move from WPML or Polylang to Blueky
nav_title: Migrate from WPML
description: Test run, then move languages, translations, menus and site name from WPML or Polylang into Blueky Languages and turn the old plugin off safely.
---

If the site runs WPML or Polylang, the **Move from WPML** (or **Move from Polylang**) panel in **Advanced** moves all the data into Blueky Languages in three steps. The addon reads the old plugin's data directly, so it works even after that plugin is off, and it never writes to their data.

## Before you start

While the old plugin is on, the **Languages** page shows the to-do "WPML is still running": the addon only moves data and changes nothing on the visitor side. Back up the site before step 2 because it writes data. The panel only appears when WPML or Polylang data is found.

## The three steps

| Step | Button | What it does |
|---|---|---|
| 1 | **1. Test run** | Read-only, writes nothing: reports what will move |
| 2 | **2. Move** (after the first time **2. Move again**) | Writes languages, the language of each page and post, translation groups, categories, menus, site names and old addresses |
| 3 | **3. Turn off WPML** | Turns the old plugin off; from then on Blueky Languages runs addresses and translations |

You can move again as often as you like. The **Move** button only becomes the main button after you run the test. Steps 2 and 3 both ask for confirmation with **Confirm** or **Cancel**; step 3 needs the permission to turn plugins off.

### Test run result

The **Test run result** box (with a **Copy** button to paste for support) lists:

- The languages and a **Content** table by type and language, with a **Missing translations** column.
- The number of categories and tags that have a language.
- A **Menus** table: which menu is used where, which menus have their own version, the old language switcher items.
- The translated **Site name**.
- How old addresses are handled: the same `/en/…` style needs no redirect; `?lang=en` addresses, per-language domains or addresses with no language code are redirected to the new `/code/…` address. For old domains, keep them pointed at this site.
- The plugins step 3 will turn off.

The **Language switcher in menu** field lets you pick the menu that gets the switcher (**Do not add**, or a menu; a menu that already has one says "already has it"). The old language switcher in menus becomes the Blueky switcher.

After the move you see "Last move: … ago · pages and posts · categories · translated menus · site name in N languages", and the notice "Moved. Check a few pages and menus, then do step 3." After step 3 the **Done** state says the old plugin is off.

::: note Same job in the guide
In the [5-screen guide](da-ngon-ngu-bat-dau), choosing the "Using WPML" card packs the test run, the move and turning the old plugin off into one **Move now and turn WPML off** button (or the name of your old plugin).
:::

## How to use it

::: steps
@step Back up and test
Open **Advanced**, press **1. Test run** and read the result.

@step Move
Press **2. Move** and confirm. Pick the menu for the language switcher if needed.

@step Check
Open a few pages, translations and menus in both languages.

@step Turn the old plugin off
Press **3. Turn off WPML** and confirm. You can turn it back on in Plugins if needed.
:::

## Next steps

Check [addresses, hreflang and redirects](da-ngon-ngu-dia-chi-seo) after turning the old plugin off, then [choose content with translations](da-ngon-ngu-noi-dung) to make sure every type is translated.
