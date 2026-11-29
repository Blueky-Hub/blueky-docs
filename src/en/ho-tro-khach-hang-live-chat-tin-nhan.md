---
title: Where Live chat messages go: tickets, email and FluentCRM
nav_title: Where messages go
description: When a visitor leaves a message in the chat box it becomes a support ticket or an email to you, and can be saved to FluentCRM with a tag.
---

A message left in the chat box does not vanish. Logged-in customers get a support ticket, everyone else becomes an email to you, and the contact can be saved to FluentCRM.

## Where a message goes

| Sender | What happens |
|:---|:---|
| A logged-in customer who may open tickets | Opens a [support ticket](ho-tro-khach-hang-xu-ly-phieu) whose subject is the first line of the message, with the conversation with the AI assistant attached if there was one. The ticket needs no department |
| A logged-out visitor, or someone logged in who may not open tickets | Sends you a **New message from live chat** email, and saves the contact if you turned that on |

The email goes to the address in **Email messages to**. Empty means the default support administrator, and if there is none, the site admin email. The email sets the visitor's address as reply-to, so you just press Reply. A note at the end says which page the visitor sent it from.

## Save contacts to FluentCRM

The **Save contacts to** option (in the **Chat box** tab) picks where each new contact goes:

| Choice | Meaning |
|:---|:---|
| **This site (FluentCRM)** | Needs FluentCRM installed on this site |
| **Other site: …** | The FluentCRM of a site linked in Blueky → Site connector, for example your community site |
| **Email only** | The message goes to your email only, no contact is saved |

The **Tag slug** field (default `live-chat`) is the tag added to the contact; the tag is created if it does not exist. Each message becomes a note titled **Live chat** on the contact. The status line next to it tells you where messages are going. With no FluentCRM and no linked site, the tab shows a hint, **Connect this site to your community site**, or install FluentCRM.

::: note The email box is never pre-ticked
The box "Email me new tips and offers" is never ticked in advance. If a visitor ticks it, the contact only becomes pending and gets FluentCRM's confirmation email, it is never subscribed directly.
:::

## Spam protection

The form has a hidden trap field, a form opened for less than 2 seconds is dropped, and a logged-out visitor can send at most 5 messages per hour per IP. Visitors see gentle errors such as "Please enter your name." or "Please enter a valid email so we can reply."

## Next steps

Work the tickets opened from chat in [handle tickets](ho-tro-khach-hang-xu-ly-phieu), and see the number of new contacts in [stats](ho-tro-khach-hang-live-chat-so-lieu).
