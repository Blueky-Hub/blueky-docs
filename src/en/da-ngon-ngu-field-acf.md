---
title: "ACF fields: translate or share across languages"
nav_title: ACF fields
description: Choose for each ACF field whether every language keeps its own text or all share one value like price, date and image; know what gets overwritten on save.
---

If the site uses ACF, the **Advanced** panel on the **Languages** page has an **ACF fields** table. Each top-level field of the field groups tied to the translated content types picks one of two modes. Without ACF, or without field groups, the table does not appear.

## The two modes

| Label | Meaning | Fits |
|---|---|---|
| **One version per language** | Each language keeps its own text | Subtitles, descriptions, body text |
| **Same in every language** | Change it in one language and every translation follows | Price, date, image, number |

If you have not chosen, the addon uses a default by field type. Types shared by default: number, range, true/false, date, time, image, gallery, file, select, checkbox, radio, button group, color, Google map, email, URL and oEmbed. Every other type, including text and fields that point to other posts, defaults to **One version per language**. Layout-only types (tab, message, accordion) hold no value and are not in the table.

The table shows **Field** (name and key), **Type** and **In each language**. Rows of a repeater and fields inside a group follow their parent field.

::: caution Values get copied over
Fields set to **Same in every language** copy the main version's value over every other language on the next save. Translated text in those fields is replaced.
:::

## How to use it

::: steps
@step Open Advanced
On the **Languages** page, open **Advanced** and find **ACF fields**.

@step Set the mode per field
Change the **In each language** select of the field.

@step Press Save
From the next post save, shared fields are synced between versions of the same group.
:::

## Price and Booking

Price, season and deposit of tours have their own box in [content with translations](da-ngon-ngu-noi-dung), so you do not need to tune them with ACF. When you create a translation with the [Language box](da-ngon-ngu-ban-dich), ACF fields are copied from the original first, then you translate the text.
