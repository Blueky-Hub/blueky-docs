---
title: Edit menu items, add links and build a Mega menu
nav_title: Menu items and Mega menu
description: Add pages, posts, categories and links to a menu, drag to reorder or nest items, rename in place and build a multi-column Mega menu with Blocksy.
---

Once you have a menu, the main work is adding items and ordering them. Every change stays in your browser until you press **Save** (Ctrl+S), so you can experiment freely and go back.

## Add items to the menu

::: steps
@step Open the add panel
Press **+ Add items** under the list. A panel opens with the tabs **Pages**, **Posts**, **Categories**, **Archives** and **Custom link**.

@step Choose items
On the first tabs, search with the **Search** box and pick one or more items. An item already in the menu says **in menu**. The **Archives** tab says "This site has no archive pages to add." when there are none.

@step Add them to the menu
Press **Add to menu** (or **Add n to menu** when you picked several). For a custom link, paste the **Address** (`https://…` or `/page/`), type a label and press **Add link**.
:::

A site running Blueky Languages also has a **Language switcher** button: it adds an item that lets visitors change language right in the menu.

## Edit and move each item

Each row has a handle, an icon for the item type (page, post, category, archive, link), the label, a shortened address and a group of buttons.

- **Drag the handle** to move an item; drag it to the right to make it a sub-item. With the keyboard, focus the handle and use the arrow keys: up and down move, right makes a sub-item, left moves out one level.
- **Click the label** to rename it in place. For a custom link you can also edit the **Address**. Press **Done** to confirm.
- **Open** (the arrow pointing out) opens the item's link in a new tab so you can check it.
- The **⋯** menu (**More**) has **Move up**, **Move down**, **Make sub-item**, **Move out one level** and **Remove from menu**. These commands help when dragging is not possible, for example on a phone.
- **New tab**: a small switch that opens the item's link in a new tab. It shows only when you have switched on **Menu items in a new tab** in **Settings** › **WordPress clean-up**.

The top bar has **Undo** (Ctrl+Z), **Redo** (Ctrl+Shift+Z) and **Save** (Ctrl+S). The status shows **Unsaved changes**, **Saving…** and then **Saved**. If saving fails, the screen says "Not saved" and keeps your changes.

::: note Limits and saving rules
A menu saves at most 300 items. An item removed from the list is deleted from the menu when you save. Existing items keep their class, target and description; page and category items always take their type and ID from the site's data, never from the browser.
:::

## Mega menu (Blocksy theme)

When the site uses the Blocksy theme and the Mega menu extension is on, the **⋯** menu of each item gains **Mega menu, badge** (top-level items) or **Display, badge** (sub-items).

| Option | What it does |
|---|---|
| **Mega menu** | Switch on so a top-level item opens a wide panel with its sub-items as columns |
| **Columns** | The number of columns in the panel |
| **Width** | **Container**, **Full screen** or **Custom** |
| **Content full width too** | Makes the content inside full-screen wide as well |
| **Item shows as** | **Link**, **Column heading** or **Hidden** |
| **Badge** | A small word next to the item, such as "New" or "Hot"; empty shows nothing |

Set a sub-item to **Column heading** to title each column. A top-level row shows a "Mega · n col" chip once it is on. In addition, with Blocksy the **⋯** menu has a command that opens WordPress's menu screen at that item, where the theme keeps icon and colour options: **Icon, colors** when Mega menu is available, or **Mega menu, icon, badge** when it is not.

## Next steps

Go back to [Menus](noi-dung-menu) to choose where the menu shows, or see [Page structure](noi-dung-trang) to reorder pages before putting them in a menu.
