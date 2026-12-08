---
title: Support ticket notification emails for customers and staff
nav_title: Notification emails
description: Switch each customer and staff email on or off for new tickets, replies, status changes and assignments, and see the subject of every email.
---

The **Emails** tab in Support settings has six switches in two columns: sent to customers and sent to staff. All six are on by default. If the site has WooCommerce, the emails use the shop email template; otherwise they go out as plain HTML.

## The switches

| Column | Switch | Sent when |
|:---|:---|:---|
| **Customer** | **Ticket received** | The customer just sent a ticket |
| | **New reply** | Staff reply to the ticket |
| | **Status changed / completed** | The ticket moves to **In progress**, **On hold** or **Completed**, and when it closes automatically |
| **Staff** | **New ticket** | A new ticket arrives, sent to the owner and the department's shared email |
| | **Customer replied or closed** | The customer replies or closes the ticket |
| | **Ticket assigned to them** | A ticket is assigned to that person (not sent when you assign it to yourself) |

The statuses **Open**, **Answered** and **Customer replied** send no extra status email, because a reply email already covers them.

## Signature under replies

The **Signature** box in this tab adds a block of text under every staff reply, in the reply email and in the support portal. Use plain text, up to 1000 characters; links become clickable. A staff member with their own signature in **Your profile** (the **Your signature** box) uses that instead of the shared one.

## Email subjects

| Sent to | Subject (the number in square brackets is the ticket number) |
|:---|:---|
| Customer | [#no.] We received your request · [#no.] New reply · [#no.] Ticket completed · [#no.] Status: … · [#no.] Ticket closed automatically |
| Staff | [#no.] New ticket (priority) · [#no.] Customer replied · [#no.] Closed by the customer · [#no.] Assigned to you |
| Site owner (Live chat) | New message from … (site name) |

Buttons in the emails are **View ticket**, **View and reply**, **Open and reply**, **Open ticket** and **Reopen ticket**. Staff emails lead into the ticket screen in the admin, customer emails lead into the [support portal](ho-tro-khach-hang-cong-ho-tro).

::: note Reply time
The **Ticket received** email only says you will reply as soon as possible and promises no specific time. Blueky Support has no field for an expected reply time.
:::

## Emails from Live chat

When a visitor who cannot open a ticket sends a message from the [chat box](ho-tro-khach-hang-live-chat-tin-nhan), you get a **New message from live chat** email. Reply straight to that email and the visitor receives your answer, because the visitor's address is set as the reply-to. This email has no switch of its own.

## Next steps

See which status triggers which email in [statuses and priorities](ho-tro-khach-hang-trang-thai-uu-tien), or set a department's shared email in [departments and staff](ho-tro-khach-hang-phong-ban-nhan-vien).
