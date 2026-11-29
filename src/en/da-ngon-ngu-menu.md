---
title: A separate menu for each language
nav_title: Menus per language
description: Create a menu for one language in the Blueky Menus screen, or share the main menu so its links switch to each page's translation by themselves.
---

Each language can use the main menu or have a menu of its own. Editing menus per language is done only in the Blueky **Menus** screen, so there is one place for the job.

## Two ways for a language

- **Use the main menu**: a language with no menu of its own uses the main language's menu, and links to pages in it switch to the translation of that page by themselves.
- **Its own menu**: you create a menu for that language, copied from the main menu, then edit item names and order as you like.

On the **Languages** page, the **Menu per language** row only shows the state and has an **Open Menus** button. The state is "Using the main menu" or "%d menus have their own version".

## How to use it

::: steps
@step Open the Menus screen
Press **Open Menus** on the **Menu per language** row, or go to Blueky › Menus.

@step Pick the main menu that needs a version
The own menus of other languages sit in the **Menu per language** bar above the matching main menu; they do not appear as separate menus in the list.

@step Create a menu for a language
Press the plus "Give a language its own menu (copied from the main one)" and pick the language.

@step Edit the items
Edit the new menu like any menu. To add a language switch, add the **Language switcher** item (the `#bk-lang` link).
:::

## Delete a language menu

Deleting the menu of one language asks "Delete the %s menu? Pages in this language will use the main menu again." Afterwards the notice reads "Deleted. That language uses the main menu again." Deleting the main menu itself also removes its items and its language versions, and this cannot be undone.

::: note The language switcher item
The `#bk-lang` link becomes one item per language by itself. See the [language switcher](da-ngon-ngu-nut-chuyen) for the other ways to place it.
:::

## Next steps

If you just moved from WPML or Polylang, menus by location are moved for you: see [moving from the old plugin](da-ngon-ngu-chuyen-tu-wpml). The site name in the browser tab also changes per language: see [site name and SEO titles](da-ngon-ngu-ten-site-seo).
