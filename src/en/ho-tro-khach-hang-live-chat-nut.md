---
title: Live chat button: icon, colour, position and open links
nav_title: Chat button
description: Adjust the floating chat button: how it opens, icon, text, colour, effect, position, devices, and links or a shortcode that open chat from other buttons.
---

The **Button** tab decides how the chat button looks, where it sits and what happens on a tap. See the result in the preview on the right, then press **Save**.

## Options

| Option | Default | Choices and notes |
|:---|:---|:---|
| **On tap** | **Open first channel** | **Open first channel**, **Show channel list**, **Open chat box** (see the [overview](ho-tro-khach-hang-live-chat-tong-quan)) |
| **Icon** | Chat bubble | **Chat bubble**, **Message**, **Typing**, **Support**, **Question**, **AI**, **Bot**. Shown only when the mode is not open-first-channel |
| **Button text** | Empty | A few words next to the icon, for example "Chat with us"; the button becomes a pill. Empty means icon only |
| **Color** | Site color | Colour of the button and the chat box. Site color is the support portal colour or the Brand profile primary colour. In open-first-channel mode the button keeps the app colour unless you pick one |
| **Effect** | **Pulse** | **None**, **Pulse** (a soft ring when the button appears, three beats when the invite shows), **Shake** (a gentle shake when the invite shows). Off for visitors who ask their device for less motion |
| **Position** | Bottom right | Bottom left or bottom right |
| **Devices** | Phone and computer | Phone and computer, phone only, computer only |
| **Spacing** | 24 / 24 px computer, 16 / 16 px phone | Distance from the screen side and bottom, 0 to 200 px. The phone home bar is added automatically. Raise the bottom if the button covers a back-to-top button |
| **Title** | Empty | Top of the channel list and of the chat box. In the chat box, empty means your site name. The built-in text is "Get in touch" |
| **Small button** | Empty | Text on the side button next to the main one, for example "Quick question". Empty means a round button. Hidden in chat box mode |

## Open chat from another button or link

The **Open from a link** option lists four codes you click to copy: `#chat`, `#chat-human`, `#chat-ai`, `#chat-form`. Put one of them as the address of any button or link on your site and it opens the chat. In chat box mode, `#chat-human`, `#chat-ai` and `#chat-form` open that screen directly.

Other ways:

- A shortcode in a post: `[blueky_chat text="Message me" view="form"]`. `view` takes `home`, `human`, `ai` or `form`; an empty `text` uses "Chat with us"; add `class` to attach CSS.
- The attribute `data-bkc-open="form"` on any element.
- In code, call `bkChat.open()` or `bkChat.open('form')`.

::: note Open first channel mode
This mode shows only the main button if you have a single channel. With several channels, the small button next to the main one opens the full list.
:::

## Next steps

Fill the chat box in [chat box](ho-tro-khach-hang-live-chat-khung-chat), or set the invite that appears next to the button in [invite](ho-tro-khach-hang-live-chat-loi-moi).
