---
title: Member tags, tagging and opening spaces by tag
nav_title: Member tags
description: Create tags with a name and color, add them to members, let a tag open spaces or courses on its own and show page content only to people with a tag.
---

**Member tags** let you group members (for example VIP, New member), let a tag open spaces or courses on its own, and show content on a WordPress page only to people who have a tag. Open it at **Blueky › Community › Member tags**.

## How to use it

::: steps
@step Create a tag
In the **New tag** card, enter a **Name** (up to 60 characters, for example VIP or New member) and pick a **Color**: Gray, Blue, Green, Amber, Red, Purple or Pink. Click **Add tag**.

@step Open spaces (optional)
Under **Opens spaces / courses**, tick spaces or courses. Members with the tag join them (students in courses); taking the tag off removes them.

@step Add the tag to members
In the **Members** table, click **Tags** on a row and then **Save**, or tick several members, pick a tag in the bar that appears above the table and click **Add tag** or **Remove tag**. The table has a **Search** box for name or email and an **All tags** filter.

@step Preview as a member
In the community, click the Blueky logo at the bottom of the sidebar, choose **Member**, then pick a level and tags in the bar at the bottom of the screen. See [View as](cong-dong-xem-nhu).
:::

## Rules for opening and removing spaces

- Members with the tag are added to the chosen spaces and courses (students in courses).
- Only spaces the tag itself added are removed. People who were in before are left alone.
- Nobody is removed while their Blueky Lite subscription still opens that space, see [Subscription plans that open spaces](cong-dong-goi-thue-bao).
- Deleting a tag: members lose it and leave the spaces it opened (a confirmation box appears).

A tag with many people syncs in the background in batches of 100; the page shows **Syncing members…** and you reload to see progress. A small tag is applied at once.

## Content only for people with a tag

Use the shortcode on a WordPress page or post:

```
[bk_tag_content tag="vip"]Content only the VIP tag sees[/bk_tag_content]
```

| Attribute | Meaning |
|:---|:---|
| `tag` | Tag slug; several tags separated by commas, and having any one of them shows the content |
| `not="1"` | Reverse it: show to people who do not have the tag |

A visitor who is not logged in counts as having no tag.

## Next steps

Open spaces from subscriptions in [Subscription plans that open spaces](cong-dong-goi-thue-bao), or look up more in [Number shortcodes](cong-dong-shortcode).
