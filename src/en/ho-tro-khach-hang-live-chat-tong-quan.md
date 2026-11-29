---
title: What Live chat is and how to turn on the chat button
nav_title: Overview
description: Live chat is a floating button that sends visitors to WhatsApp, Messenger, Zalo or a chat box with an AI assistant. See the 3 modes and 4 setup steps.
---

Live chat is a floating button in the corner of the screen that sends visitors to a messaging app they already use, such as WhatsApp, Messenger, Zalo or Telegram, in one tap. Live chat has no chat server of its own: the button opens the app of the channel you choose, or opens a compact chat box with an AI assistant and a form to leave a message.

## How it works

Open Blueky → Settings → **Support settings**, tab **Live chat**. At the top there is an **On** / **Hidden** switch; Live chat is **off** by default, and updating the addon never turns the button on for a running site. The small tabs sit on the left and a preview sits on the right.

| Small tab | What it does | Page |
|:---|:---|:---|
| **Channels** | Choose the channels visitors can message | [Channels](ho-tro-khach-hang-live-chat-kenh) |
| **Button** | Shape, colour and position of the button, and how it opens | [Button](ho-tro-khach-hang-live-chat-nut) |
| **Chat box** | Greeting, chat cards, ask the AI, leave a message (shown only in the **Open chat box** mode) | [Chat box](ho-tro-khach-hang-live-chat-khung-chat) |
| **Invite** | Gift card, invite bubble, community card | [Invite](ho-tro-khach-hang-live-chat-loi-moi) |
| **Display** | Which pages, for whom | [Display](ho-tro-khach-hang-live-chat-hien-thi) |
| **Stats** | Counts opens, taps and contacts | [Stats](ho-tro-khach-hang-live-chat-so-lieu) |

The language bar above the tabs lets each language have its own settings, see [multilingual Live chat](ho-tro-khach-hang-live-chat-ngon-ngu).

## The three button modes

The **On tap** option in the **Button** tab picks one of three:

- **Open first channel**: a tap goes straight to the first channel. The small button next to it opens the list of channels.
- **Show channel list**: a tap shows a picker with every channel. On a phone it is a sheet sliding up from the bottom, on a computer a card floating above the button.
- **Open chat box**: a chat box with three choices, **Message via apps**, **Ask the AI** and **Leave a message**.

## Get started in 4 steps

The **Live chat** tab has a **Get started in 4 steps** panel (press **Next** to move on, **Hide** to close it):

::: steps
@step Pick channels
Keep 1 to 2 channels you answer fastest. With one, visitors tap and they are there.

@step Write a greeting
One hello the way you talk, and one open question.

@step Turn on a gift
Have a free gift? Turn on the **Gift card**, a way in for people not ready to buy.

@step See it as a visitor
Look at it on a phone like a new visitor; if it looks right, turn the switch on and press **Save**.
:::

::: tip The preview
The preview has buttons for **Phone** or **Computer**, **Button** or **List**, and (when the site has members) **Stranger** or **Logged in**. While the switch is off, the preview says "Hidden from visitors".
:::

## Good to know

- Up to 10 channels.
- On the very first visit before any save, the WhatsApp channel takes the phone number from the Brand profile, plus the support portal channel.
- Saving clears the page cache so logged-out visitors see the new button at once.
- Every time a visitor taps a channel, the page pushes a `bk_chat_click` event into `dataLayer` (for GTM, GA4) and fires a `bk:chat` event.
- At the top of the tab there are **Changelog** and **Copy info for a bug report** links (site address, WordPress version, theme, Blueky addons, browser) to paste into a bug report.

## Next steps

Start with the [messaging channels](ho-tro-khach-hang-live-chat-kenh), then adjust the [chat button](ho-tro-khach-hang-live-chat-nut). To turn left messages into tickets, read [handle tickets](ho-tro-khach-hang-xu-ly-phieu) too.
