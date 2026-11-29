---
title: Send requests and notes to the developer
nav_title: Send requests and notes
description: Ask the developer for a feature or a fix inside Blueky Labs, follow it through the Waiting, In progress and Done tabs, and keep Markdown notes for the team.
---

The **Requests** page replaces long documents and scattered messages: you write what you need, the developer gets an email, takes it and marks it done right here, and you get an email when it is done. Open the page with the **Requests** button in the Labs top bar.

## How to use it

::: steps
@step Create a request
Press **New request**. Fill in **What is needed** (required), choose the **Plugin** (default **Not sure**), and add **Details**, a **Page link** and **Images** (up to 6 screenshots).

@step Send
Press **Send to** followed by the developer's name. The developer gets an email; if no email is set, Labs says it saved the request but nobody received a mail. The email subject starts with **[Blueky]**. If the site cannot send email, the request is still saved and Labs shows the error with a reminder to check the site’s mail (SMTP) setup.

@step Follow it
The request sits in the **Waiting** tab. When the developer presses **Take it** it moves to **In progress**, and when they press **Done** it moves to **Done** and you get an email.
:::

The **Details** box has a ready outline (what happens, how to reproduce, likely cause, suggested fix) so you can fill it in quickly.

## The tabs

| Tab | Content |
|---|---|
| **Waiting (n)** | Requests nobody has taken |
| **In progress (n)** | Requests someone has taken |
| **Done (n)** | Finished requests, with **Fixed in** the version when given |
| **Notes (n)** | Shared Markdown notes, see below |

## Buttons on each request

- **Take it**: moves it to **In progress** so nobody else starts it (only for other people's requests).
- **Back to waiting**: returns the request to **Waiting**.
- **Done**: marks it done and emails the sender. On the **In progress** tab, the confirm box lets you add a note and choose **Fixed in version**, or **Done without a version**.
- **Reopen**: puts a finished request back in the queue.
- **Sent** (greyed): your own request, which you cannot mark done yourself.
- **Copy**: copies the request to paste into an LLM; the top bar has a button that copies the whole tab you are viewing.

You can tick several rows and press **Take selected**, **Back to waiting** or **Done**; your own requests are skipped. When you mark a whole batch done on the **In progress** tab, the **Note for this batch** box saves a note in the **Notes** tab together with the IDs of the selected requests.

## Notes

The **Notes** tab keeps what you need to remember: the **New note** box takes Markdown (up to 20000 characters), then press **Save note**. Every Blueky admin sees it and no email is sent. Each note has **Copy**, **Link requests** (choose the related requests, then **Save links**), **Edit** and **Delete** (delete cannot be undone, linked requests are kept).

A request is usually work outside an [experiment](blueky-labs-tong-quan): a new feature or a bug to fix. For a change you have already tested, use [Send to merge](blueky-labs-gop-vao-addon).
