---
title: Place the language switcher on your site
nav_title: Language switcher
description: Put the language switcher in a Blocksy header, a menu or a shortcode, choose its display style and understand the language hint for visitors.
---

The language switcher lets visitors jump to the translation of the page they are on; where there is no matching translation (an archive, for example) it takes them to the home page of that language. It only shows when the site has at least two languages.

## Three ways to place it

The **Language switcher** panel on the **Languages** page reads **In the header** or **Not placed yet** (on Blocksy) and lists the ways:

| Way | How |
|---|---|
| Blocksy header | In Customize › Header, drag the **Language** element where you want it; there is a link to open Customize |
| Menu | Add a **Custom link** with the address `#bk-lang`; it becomes one item per language |
| Page or widget | Paste the shortcode `[blueky_lang style="codes"]` (the **Copy** button sits next to the field) |

The shortcode takes `style`: `list` (full names, the default), `codes` (EN · VI) or `dropdown`.

The **Language** element in the Header Builder has three options: **Display style** (**EN · VI**, **Full names**, **Dropdown**, default dropdown), **Button type** (**Automatic**, **Always a list**, **Always a switch**; applies to the dropdown style) and **Element Visibility** (**Desktop**, **Tablet**, **Mobile**). A Blocksy site with two or more languages gets the switcher placed once automatically: on desktop at the end of the middle row, on mobile right before the menu button. If you move or remove it, the addon does not put it back; a menu that already has `#bk-lang` is skipped so two switchers do not show.

With exactly two languages, the dropdown style becomes a switch button (flag and code, for example EN) that goes straight to the other language. With three or more languages the button is always a list. After a visitor switches, the new page shows a small notice, for example "Switched to English · Tap VI for Tiếng Việt". A `#bk-lang` item in the footer menu shows as a row of language names.

::: note Pages with their own language
On a page, post or category with its own language, a language with no published translation is left out of the switcher. On the home page and on pages that are not translated content, every language shows.
:::

## Hints and remembering the visitor's choice

- A visitor on the home page `/` for the first time, when the main language is not Vietnamese but the site has Vietnamese: if the browser says Vietnamese or the time zone is Vietnam, the visitor is sent to `/vi/` once per session. This does not apply to logged-in users and never moves a visitor who is on an address with its own language.
- On other pages a small hint "Language name →" (with a close × button) invites the visitor to the translation that fits their earlier choice or browser language. This hint does not show on 404 and search pages. The addon does not redirect here, to protect SEO.
- The visitor's choice is remembered in the browser; a visitor who opens the home page with `?lang=vi` is also sent to `/vi/`.
- Administrators already have a **Language** menu in the floating admin bar, so they do not see the hint.

## How to use it

::: steps
@step Choose where to put it
Open the **Language switcher** panel on the **Languages** page and pick header, menu or shortcode.

@step Place it
Follow the chosen way in the table above; for the shortcode press **Copy** and paste.

@step Change the display style
Pick **Display style** and **Button type** in the Header Builder, or change the shortcode `style`.

@step Test as a visitor
Open the site in a private window and press the language switcher.
:::

## Next steps

For a different menu per language, see [a separate menu for each language](da-ngon-ngu-menu). How `/code/` addresses and hreflang work: [addresses and SEO](da-ngon-ngu-dia-chi-seo).
