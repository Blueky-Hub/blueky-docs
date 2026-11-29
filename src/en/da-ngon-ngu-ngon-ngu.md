---
title: Add, remove and change the main language
nav_title: Manage languages
description: Add a language in the Languages panel, remove one you no longer use and set the main language; understand /code/ addresses and what happens to content.
---

The **Languages** panel is the first table on **Blueky › Settings › Languages**. Here you decide which languages the site speaks and which one is the main language.

## The Languages table

| Column | Meaning |
|---|---|
| **Language** | The code (uppercase) and the name visitors see; the main language has a **main** label |
| **Address** | The home path of that language: `/` for the main language, `/en/` for English |
| **Content** | How many pages and posts belong to that language (counted over the content types being translated) |

The first language is the main one: its addresses have no prefix. Other languages live under `/code/`. The (?) next to the title reminds you that changing the main language changes the addresses of both languages.

## Add a language

::: steps
@step Choose the language
In the **Add language** field, pick from the list (languages you already have are left out). The code becomes the address prefix, for example `/vi/` for Vietnamese.

@step Set the name shown to visitors
**Name shown to visitors** is filled with the native name (Tiếng Việt, English, Français…). Edit it, or leave it empty to use the native name.

@step Press Add
You see the notice "Language added. Existing content was set to the main language."
:::

The list has 26 languages, from Vietnamese, English, French, German, Japanese, Korean and Chinese to Lao, Khmer and Thai. A site can have up to 20 languages. The code must look like `en`, `vi` or `pt-br`; otherwise you see "Language code must look like en, vi or pt-br."

While the site has one language, the top of the page shows an **Add a second language** to-do with an **Add language** button.

## Make a language the main one

Press **Make main language** on the row you want, then confirm "Make this the main language? The addresses of the two languages swap; Google needs time to learn them again." The main language loses its prefix and the old one gets a prefix.

## Remove a language

Press **Remove**, then confirm "Remove this language? Its translations are kept but no longer shown." The translations stay as drafts you can still open in the list. The site name, tagline and SEO title templates set for that language are deleted. The main language cannot be removed.

::: caution Another translation plugin is on
While WPML or Polylang is still running, the to-do reads "WPML is still running" and the addon only moves data. See [moving from the old plugin](da-ngon-ngu-chuyen-tu-wpml).
:::

## Next steps

Choose the [content types that get translations](da-ngon-ngu-noi-dung), then [create translations page by page](da-ngon-ngu-ban-dich). Learn how addresses work in [addresses and SEO](da-ngon-ngu-dia-chi-seo).
