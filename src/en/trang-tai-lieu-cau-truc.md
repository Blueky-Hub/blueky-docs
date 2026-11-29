---
title: Docs structure and the Truth vault
nav_title: Docs structure
description: Use the drag-and-drop tree to create doc sets, add docs, set the order, nest sub-pages and edit the whole vault as a Markdown outline.
---

The **Docs structure** screen (opened from the **Truth vault**) is where you create doc sets, add docs and drag them into order. Changes reach the site only when you press **Save**.

## How to use it

::: steps
@step One set per topic
**New doc set** creates a new box; the **Doc sets** button (in the **View modes** menu) renames or reorders them. A set is only assigned to top-level docs; sub-pages follow the set of their root.

@step Add a doc
Type a title in **New doc in this set…** at the bottom of a set and press **Add**. The new doc is a draft.

@step Drag to arrange
Drag the handle up, down or sideways to nest under another doc. **Undo** and **Redo** are above the tree.

@step Edit quickly
Click a doc to edit its settings and Markdown content right in the tree (see [Write a doc](trang-tai-lieu-soan-bai)).

@step Save
Press **Save** or Ctrl+S. The status shows **Unsaved changes**, then **All changes saved**.
:::

## Buttons and actions on the tree

| Label | Use it to |
|---|---|
| **New doc set** | Create a doc set |
| **View modes** | Open a menu: **Table view**, **View docs**, **Doc sets** |
| **Move doc set up** / **Move doc set down** | Reorder the sets |
| **Nest under the doc above (→)** / **Move out one level (←)** | Make a doc a sub-page, or move it up a level |
| **Sub-page** | Add a sub-page right under a doc |
| **Duplicate** | Copy a doc |
| **Copy public preview link** | Let others see the page before it is published |
| **Publish** | Put a draft live |
| **Move to trash** | Send the doc and its sub-pages to the trash; restore from the table view |
| **Collapse** / **Expand** | Fold or unfold a branch |

With the keyboard: focus a handle, then use the up and down arrows to move, right to nest, left to move out one level.

::: tip A doc with sub-pages is a group
A parent that only groups its sub-pages should have an empty body: opening its link redirects to the first sub-page that has content. Put the real introduction in the first sub-page.
:::

## Edit the whole vault as a Markdown outline

The **Markdown** button (an advanced tool you switch on in **Settings** › **Your profile**: see [Write a doc](trang-tai-lieu-soan-bai)) shows the whole vault as one outline to copy or paste. Each set is a line `# Set name {set:ID}`; each doc is a line `- Title {#ID}`, indented two spaces per level.

- A line without `{#ID}` creates a new draft page (you see **%s new draft pages will be created.**).
- Deleting a line moves that page to the trash after you confirm.
- **Apply** saves, **Discard** goes back. A wrong line is reported with its line number, for example an unknown set ID or an indent of more than one level.

## Next steps

Write content in [Write a doc](trang-tai-lieu-soan-bai), or choose how pages look in [Docs appearance](trang-tai-lieu-giao-dien).
