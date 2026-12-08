---
title: Send requests and notes to the developer
nav_title: Send requests and notes
description: Ask the developer for a feature or a fix inside Blueky Labs, follow it through the Waiting, In progress and Done tabs, and keep Markdown notes for the team.
---

The **Requests** page replaces long documents and scattered messages: you write what you need, the developer gets an email, takes it and marks it done right here, and you get an email when it is done. Open the page with the **Requests** tab at the top of Labs.

## How to use it

::: steps
@step Create a request
Press **New request** (the button at the top of Labs, next to **New experiment**). Fill in **What is needed** (required), choose the **Plugin** (default **Not sure**), and add **Details**, a **Page link** and **Images** (up to 6 screenshots).

@step Send
Press **Send to** followed by the developer's name. The developer gets an email; if no email is set, Labs says it saved the request but nobody received a mail. The email subject starts with **[Blueky]**. When several requests arrive close together, Labs combines them into one summary email per recipient, sent within 5 minutes at most. If the site cannot send email, the request is still saved and Labs shows the error with a reminder to check the site’s mail (SMTP) setup.

@step Follow it
The request sits under **Waiting**. When the developer presses **Take it** it moves to **In progress**, and when they press **Done** it moves to **Done** and you get an email.
:::

The **Details** box has a ready outline (what happens, how to reproduce, likely cause, suggested fix) so you can fill it in quickly.

## The ways to view requests

The **View** select at the top of the Requests page has these choices.

| Choice | Content |
|---|---|
| **Waiting (n)** | Requests nobody has taken |
| **In progress (n)** | Requests someone has taken |
| **Done (n)** | Finished requests, with **Fixed in** the version when given |
| **Declined (n)** | Requests that were declined, with the reason |
| **Notes (n)** | Shared Markdown notes, see below |
| **Trash (n)** | Deleted requests, which you can restore within 30 days |

## Buttons on each request

- **Take it**: moves it to **In progress** so nobody else starts it (only for other people's requests).
- **Back to waiting**: returns the request to **Waiting**.
- **Done**: marks it done and emails the sender. Under **In progress**, the confirm box lets you add a note and choose **Fixed in version**, or **Done without a version**.
- **Decline**: press it and enter a reason (required) in the **Decline this request** box; the sender gets an email with the reason and the request moves to **Declined**. For your own request, only the developer can decline it.
- **Edit** (pencil icon) and **Delete**: edit the request, or move it to the trash (the confirm box says you can restore it within 30 days).
- **Reopen**: puts a finished request back in the queue.
- **Sent** (greyed): your own request, which you cannot mark done yourself.
- **Copy**: copies the request to paste into an LLM; a button copies the whole view you are looking at (when turned on in the **Settings** tab of Labs).

You can tick several rows and press **Take selected**, **Back to waiting** or **Done**; your own requests are skipped. When you mark a whole batch done under **In progress**, the **Note for this batch** box saves a note in the **Notes** tab together with the IDs of the selected requests.

## Notes

The **Notes** view keeps what you need to remember: the **New note** box takes Markdown (up to 20000 characters), then press **Save note**. Every Blueky admin sees it and no email is sent. Each note has **Copy**, **Link requests** (choose the related requests, then **Save links**), **Edit** and **Delete** (delete cannot be undone, linked requests are kept).

A request is usually work outside an [experiment](blueky-labs-tong-quan): a new feature or a bug to fix. For a change you have already tested, use [Send to merge](blueky-labs-gop-vao-addon).
