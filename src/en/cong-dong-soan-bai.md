---
title: Write posts in Markdown inside the community portal
nav_title: Write in Markdown
description: Administrators write posts in Markdown with syntax coloring, preview and saved drafts, then insert them into the FluentCommunity Create post box.
---

The **Markdown** button lets administrators write long posts, with code blocks and tables, right inside the community portal. Only site administrators see it; ordinary members keep using the FluentCommunity editor. There is nothing to turn on in Experience: the addon has it by default.

## How to use it

::: steps
@step Open the popup
In the portal, open the **Create post** box and click the **Markdown** button next to the GIF button. The popup loads whatever is already in the editor.

@step Write and preview
Type Markdown; the syntax is colored. Click **Preview** to see the post exactly as it will appear (it uses FluentCommunity's own renderer).

@step Save a draft if you are not done
Click **Save draft** or press <kbd>Ctrl</kbd>+<kbd>S</kbd>. The addon never saves on its own: a status line tells you when changes are unsaved. Drafts live on the server per person and reopen from the **Drafts** list.

@step Insert into the post
Click **Insert into post**. The whole content of the FluentCommunity editor is replaced with your Markdown, and you publish the post as usual.
:::

## Limits

| Item | Limit |
|:---|:---|
| Drafts per person | 20 |
| Length of one draft | 50 KB |
| All drafts of one person | 512 KB |

Over a limit, the popup says it could not save and tells you to split the draft or delete an old one.

::: caution Insert replaces everything
**Insert into post** replaces all the content already in the editor; it does not append. Save a draft first if you still need the old text.
:::

## Code blocks are colored for everyone

Code blocks in posts are colored when other people read them, not only for administrators. FluentCommunity drops the language label when it renders a post, so the colorer uses one common rule set for every language.

## Next steps

See the formatting bar every member gets in [Clean feed and posting](cong-dong-bang-tin), or check a post with [View as](cong-dong-xem-nhu).
