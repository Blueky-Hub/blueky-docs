---
title: "Menus: create a menu and choose where it shows"
nav_title: Menus
description: Create a new menu, add the main pages up front, switch on where it shows such as header, footer or phones, and make a separate menu per language.
---

Blueky's **Menus** screen replaces WordPress's Appearance › Menus: one place to create menus, choose which menu shows where and edit each item. This page covers creating and placing menus; editing items is in [Edit menu items and Mega menu](noi-dung-menu-muc).

## Open the Menus screen

Go to **Settings** › **Menus**. The card description says: create menus, add pages and links, choose where they show. You need permission to edit the site's theme options (the `edit_theme_options` capability).

At the top is the **Choose a menu** box, listing each menu with its item count ("12 items") and where it currently shows. A menu not shown anywhere says **not shown anywhere** and is greyed out. The menu in the header opens first. Choose **New menu** to create one.

## How to use it

::: steps
@step Pick or create a menu
Open **Choose a menu**, pick an existing one, or **New menu** (the first time it is **Create your first menu**).

@step Name it and add the main pages
Type a **Menu name** (suggested "Main menu"). Keep **Add the main pages (n)** ticked if you want the menu to start with the site's top-level pages, with their sub-pages (up to 12 top-level pages and 8 sub-pages each; the home page goes first and comes without sub-pages). The cart, checkout, account and privacy pages are not added.

@step Switch on where it shows
In the **Where does this menu show?** box, switch on the places you want. Each place holds one menu, so switching on a place that already has another menu replaces it.

@step Press Create menu, then add items
Press **Create menu**, then add and arrange items in the menu editor.
:::

## Where a menu shows

Each place has a switch and a small status line: **Showing this menu**, **Will replace "menu name" with this menu**, **Will show this menu** or **No menu here yet**. The usual places:

| Place | Note |
|---|---|
| **Header · main menu** | The main menu at the top of the page |
| **Header · second menu** | A second menu at the top of the page |
| **Footer** | The menu in the footer |
| **Menu on phones** | A separate menu for small screens |
| **Docs pages · top bar** | The top bar of documentation pages |

The list of places comes from the active theme, so names and counts may differ per theme. A menu placed in a footer Menu widget also counts as showing. For an existing menu, a change of place takes effect only after you press **Save**. The **Shows at:** line above the item list tells you where the menu shows; for a menu not shown anywhere, that line asks you to choose a place.

## Menus per language

When the site runs Blueky Languages, a bar for menus per language sits above the editor: the tab of the main language (labelled **main**) and the tab of each language that has its own menu. Press **+ Language** and choose a language to give it its own menu: Blueky copies the main menu, and links to pages and categories switch to their translation where one exists.

A language without its own tab uses the main menu, and page links switch to the translation when displayed. Add a tab only when that language needs different items. The **Delete menu** button with the language name at the bottom of that tab only makes that language use the main menu again.

## Rename and delete a menu

Click the menu name at the top of the editor (hint **Rename menu**) to rename it; two menus cannot share a name. The **Delete menu** button at the bottom asks you to confirm, because its items (and other-language versions) are deleted too and this cannot be undone.

::: caution A menu on a site with visitors
Changing or deleting a menu on a site that already has visitors can break old links. Check carefully before saving.
:::

## Next steps

Go to [Edit menu items and Mega menu](noi-dung-menu-muc) to add pages, links and build a multi-column menu, or see [Page structure](noi-dung-trang) to decide which pages belong in the menu.
