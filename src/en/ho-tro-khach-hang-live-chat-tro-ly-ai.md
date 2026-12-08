---
title: The Live chat AI assistant answers from your docs
nav_title: AI assistant
description: Turn on the AI assistant for the chat box: what it needs, how it answers only from your Docs, when it hands over to you, and the abuse limits.
---

The AI assistant answers visitors right in the chat box, using only your Truth vault, the published Docs articles, with a link to the source. When it does not know, it hands over to you: the visitor leaves a message.

## What it needs

The **Chat box** tab shows **AI assistant is off** with a **Turn it on in 2 minutes** button while a requirement is missing. The **AI assistant** dialog lists three requirements, each with a tick or a banned mark and a **Set up** button:

| Requirement | Where |
|:---|:---|
| The **Blueky Docs** addon (your Truth vault) | Turn it on in the Addon store |
| An **AI key** in AI settings | The **Open AI settings** button in the dialog |
| At least one published doc | Write and publish a Docs article |

Once everything is there, the **Ask the AI** choice under **Visitors see** works and can be switched on or off.

## Let the AI read more content

By default the AI reads only Docs articles. In the **Chat box** tab, **AI also reads** lets it read published posts of the types you tick (for example lessons) and pages by ID (comma separated). Up to 200 posts, 20,000 characters each. When a visitor asks from one of these pages, the AI always reads that page.

::: caution Members-only content
Members-only content becomes readable through the AI. Pick only what you are fine to share.
:::

The **Opened from a link** option has a **Prefill the page title** box. When a visitor taps a `#chat` link inside a post, the message box starts with the **Prefilled text**, where `{title}` is the page title.

## How the assistant works

::: steps
@step The visitor types a question
On the **Ask the AI** screen, or in the **Quick ask** box of the first screen when you turned that on.

@step The assistant searches your docs
The site sends the AI the question, a few earlier turns of the conversation, the 5 best-matching document excerpts and the table of contents. The visitor's name and email are not sent.

@step It answers with sources
The visitor sees the answer with **Sources**, the Docs pages the assistant used. Under the box a line reads "Answers come from the docs of … and may be imperfect."

@step It hands over when needed
If the assistant cannot answer, or the visitor wants a person, the box suggests opening a ticket or sending a message. The conversation with the assistant is then attached to the message.
:::

When something goes wrong, the visitor sees **Answering…** and then a **Try again** button. Set the name shown for the assistant in **AI name** and the line under its card in **AI description**.

::: note The assistant's words are not promises
The attached conversation log is sent by the visitor's browser and the site cannot verify it. Staff should not treat the assistant's lines as commitments.
:::

## Abuse limits

| Limit | Level |
|:---|:---|
| Questions to the AI per IP address | 20 in 10 minutes |
| Questions to the AI per day | 300 for logged-out visitors, with a separate allowance for logged-in people |
| Length of one question | 800 characters |
| Messages sent by logged-out visitors | 5 per hour per IP |

Past a limit, the visitor sees a note to wait a few minutes or to send you a message. The numbers of questions the AI answered and passed to you are in [stats](ho-tro-khach-hang-live-chat-so-lieu).

## Next steps

See where left messages go in [messages and contacts](ho-tro-khach-hang-live-chat-tin-nhan), and adjust the other cards in the [chat box](ho-tro-khach-hang-live-chat-khung-chat).
