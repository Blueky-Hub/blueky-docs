---
title: Live chat stats: opens, gift taps, contacts and orders
nav_title: Stats
description: Read the Live chat Stats tab: the four main numbers, the visitor journey across 5 groups, the 14-day chart and how each figure is counted.
---

The **Stats** tab counts on your own site and sends no data to third parties. The numbers cover the last 7 days and leave out administrators. Data is kept for 60 days.

## The four main numbers

Always visible at the top of the tab, with the change against the previous 7 days:

| Number | Meaning |
|:---|:---|
| **opened the chat** | A visitor opened the box or the picker |
| **tapped the gift** | A visitor tapped the gift card |
| **gift sign-ups from chat** | People who signed up for the gift after going through chat |
| **new contacts** | New visitors who left an email |

The line below sums up the share of visits that open the chat, the share of AI questions answered and the orders after the chat.

## See details

Press **See details** to open the **Visitor journey** with a 7 days and a 30 days column. There is a **Hide rows at 0** box. Each group shows its total and the rate into the next group.

| Group | Rows |
|:---|:---|
| **Reach** | **Visits**, **Invite shown**, **Invite tapped**, **Opened the box** |
| **Choice** | **Picked: chat**, **Picked: AI**, **Picked: message**, **Quick ask** |
| **Gift and community** | **Tapped the gift**, **Gift sign-ups from chat**, **Community card** |
| **Channels** | One row per channel in use (number of taps) |
| **Results** | **Messages sent**, **Questions from customers**, **New contacts (left an email)**, **Orders after using the chat** |
| **AI assistant** | **Questions to AI**, **AI answered**, **AI passed to you**. Shown only when the AI assistant is on and working |

Below is the bar chart **Last 14 days**, one bar per day; use the **Metric** list to see any row above.

## How each figure is counted

- **Visits**: once per browser session.
- **Opened the box**: once per page view.
- **Channel and gift**: each tap.
- **Orders**: WooCommerce orders from visitors who used the chat in the last 30 days, recognised by the site's own cookie `bkc_chat`.

If no visitor has reached a page with the chat button yet, the tab says "No visits counted yet".

::: note Data for GA4 and GTM
Besides these numbers, each channel tap also pushes a `bk_chat_click` event into `dataLayer`, so you can measure more with GTM or GA4.
:::

## Next steps

No opens yet? Check [display](ho-tro-khach-hang-live-chat-hien-thi) and the [chat button](ho-tro-khach-hang-live-chat-nut). To raise contacts, try the [gift card and invite](ho-tro-khach-hang-live-chat-loi-moi).
