---
title: Create and manage translations of each page
nav_title: Manage translations
description: Use the Language box, the Language column and the filter to add translations, follow Missing, Draft, Published and Needs update, and detach a version.
---

Each page, post or item with its own language belongs to a translation group. You create and follow those versions in three places: the **Language** box while editing, the **Language** column in lists, and the **Language** field of categories and tags.

## The Language box while editing

The box sits in the side column of the edit screen for the types you have [chosen to translate](da-ngon-ngu-noi-dung). The select at the top says which language this post belongs to. For a new post that is not saved yet, the box says "Save once to add translations."

Below it is one line for each other language:

| Shown | Meaning |
|---|---|
| **+ Add %s** | No translation yet: press to create a draft that copies the title, content, excerpt, featured image, custom fields, categories (the translated category when there is one) and slug, then opens the edit screen |
| **Translate with AI** | Also creates a draft but has AI translate it: see [translate pages with AI](da-ngon-ngu-dich-ai). Shown only when AI is ready |
| Post title (link) | A version exists: press to open it; the **main** tag marks the group's original |
| **Missing** / **Draft** / **Published** | State of the version in that language |
| **Needs update** | The original was edited after the translation was last saved |

A translation is a draft until you publish it; only you see it before that. While a create button works, the box shows "Working… the page will reload when the translation is ready."

### The Needs update flag

When the original is edited later, the translation shows the note "The version this was translated from changed after this one was last saved. Update it, then Save." with two links: **Open main version** and **Already matches**. Use **Already matches** when the original only had a small edit and the translation is still right. Saving the translation also counts as matching.

### Detach from translations

When the group has two or more versions, the bottom of the box has **Detach from translations** (confirm "Detach this version from its translations?"). The detached version becomes an independent post. If you change the language select to a language that already has another version in the group, the post detaches by itself so each language keeps one version.

## The Language column in lists

Lists of the chosen types have a **Language** column with one chip per language:

- Solid chip: the version you are looking at.
- Outlined chip: a translation exists, press to edit; it carries a `!` when it needs an update.
- Dashed chip `+EN`: not there yet, press to create a draft.

The **All languages** filter above the list shows only the posts of one language. The Blueky Pages and Content funnel tree has an **All · EN · VI** bar that works the same way: All shows one row per translation group.

## Categories and tags

The add and edit screens of categories and tags (once [chosen to translate](da-ngon-ngu-noi-dung)) have a **Language** field and a **Language** column. On the edit screen each other language shows a link to its version, or **+ Add %s**: the addon creates a category with the same name plus the code (for example "News (EN)"), a slug with a `-en` suffix, puts it in the same group and opens the edit screen. You need the permission to edit terms of that taxonomy.

## How to use it

::: steps
@step Open the post to translate
Open the page or post in the main language in the edit screen.

@step Press Add
In the **Language** box, press **+ Add %s** (or **Translate with AI**) next to the language you need.

@step Edit and publish the draft
Adjust the text, then publish when you are happy.

@step Follow the state
When the original changes, check the **Needs update** flag in the box or in the list column.
:::

## Next steps

Addresses of translations and hreflang tags between versions: see [addresses and SEO](da-ngon-ngu-dia-chi-seo). Translations with ACF fields: see [ACF fields](da-ngon-ngu-field-acf).
