---
title: Live chat display: which pages show the button and to whom
nav_title: Where it shows
description: Choose whether Live chat shows on every page, only some pages or all but some, who sees the button, and where it hides itself such as cart, checkout, Docs.
---

The **Display** tab answers two questions: on which pages the chat button shows, and who gets to see it. It also hides itself in a few places where chat should not appear.

## Options

| Option | Choices |
|:---|:---|
| **Pages** | **All** (default), **Only** (only the places you tick) or **Except** (everywhere but the places you tick) |
| **Who** | **All** (default), **Guests** (not logged in) or **Members** (logged in) |
| **Floating button** | **Everywhere** (default), **Except** or **Links only** |
| **Hide in** | Four tick boxes, in the table below |

When you choose **Only** or **Except**, two controls appear: the page-type tick boxes and the **Addresses** box.

## Choosing pages

| Tick box | Covers |
|:---|:---|
| **Home page** | The site home page |
| **Pages** | Static pages |
| **Blog posts** | Posts |
| **Shop and products** | Shown only with WooCommerce |
| **My account** | Shown only with WooCommerce |
| Custom content types | One box for each type visitors can view (for example tours, docs) |
| **Search results** | The search results page |
| **Page not found** | The 404 error page |

The **Addresses** box takes one path per line, and `*` means anything: `/tour/*` is every tour page, and `/contact/` is one page.

## Floating button

The **Floating button** option is for pages that need chat but where the floating button and the invite bubble get in the way, for example covering a **Next** button on lessons.

- **Everywhere**: the floating button shows on every page chosen under **Pages**.
- **Except**: the floating button and the invite bubble hide in the places you choose. Use the page-type tick boxes, or type one entry per line in the box: a page ID (`123`), a post type (`type:lesson`) or an address (`/lessons/*`).
- **Links only**: no floating button. The chat opens only when a visitor taps a `#chat`, `#chat-human`, `#chat-ai` or `#chat-form` link, see [Button](ho-tro-khach-hang-live-chat-nut).

On a page where the floating button is hidden, a `#chat` link in the content still opens the chat box.

## Where it hides itself

Under **Hide in** there are tick boxes, all on by default:

- **Cart, checkout**: so chat does not distract a customer paying.
- **Embedded form pages**: Fluent Forms landing or conversational form pages.
- **Docs pages**: shown only with Blueky Docs, because Docs already has a request-support button at the end of an article.
- **Community**: shown only with FluentCommunity, hides it inside the community portal.

::: tip Want to test first
Keep the switch on **Hidden**, adjust everything, then turn it on. The preview says "Hidden from visitors" while the switch is off, and the **Devices** option in the [Button](ho-tro-khach-hang-live-chat-nut) tab decides whether it shows on phones, computers or both.
:::

## Pages in another language

Each language can have its own Display settings. For a page in a language with no tab of its own, the **Other languages** option decides between **Same as main** and **Hide the chat**, see [multilingual Live chat](ho-tro-khach-hang-live-chat-ngon-ngu).

## Next steps

Open [stats](ho-tro-khach-hang-live-chat-so-lieu) to see whether the button is used on the pages you chose, or go back to the [Live chat overview](ho-tro-khach-hang-live-chat-tong-quan).
