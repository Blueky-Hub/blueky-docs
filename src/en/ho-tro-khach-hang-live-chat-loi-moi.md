---
title: Live chat invites: gift card, invite bubble and community
nav_title: Invites
description: Add a gift card, a timely invite bubble and a community card to Live chat to turn visitors who are not ready to buy into contacts.
---

Most visitors are not ready to buy yet. The **Invite** tab has three tools that bring them closer: the **Gift card**, the **Timely invite** and **Community**. All three are off by default.

## Steps

::: steps
@step Turn on the gift card
Under **Gift card**, tick **Gift card**, then fill in the **Title** and the **Link** of the gift page.

@step Turn on the invite
Under **Timely invite**, tick **Invite bubble**, write the **Text** and choose **When** it shows.

@step Add the community
Under **Community**, tick **Community card** if you have a group to invite visitors to.

@step Save
Press **Save**, then try it in the preview.
:::

## The gift card

One card at the top of the chat box and of the picker, leading to the gift page (ebook, discount code, free trial…). The whole card is a link, one line, with no separate button. Taps are counted in [stats](ho-tro-khach-hang-live-chat-so-lieu).

| Field | Use |
|:---|:---|
| **Title** | The main line of the card, for example "Get the free guide" |
| **Second line** | Free, what you get |
| **Link** | The gift page: a path on this site, kept as typed (for example `/en/free-guide/`), or a full link |
| **Thank-you page** | Shown after signing up for the gift. The gift card and invite hide on the gift page and on this page |
| **Source in the gift link** | Default `nguon=livechat`, added to the gift link (`?nguon=livechat`) so your form or FluentCRM can tag people who came from the chat. Empty means add nothing |
| **Place** | **Above the greeting** or **Below the greeting** |

The card stays hidden from visitors until it has both a title and a link. Anyone who tapped the gift or reached the thank-you page does not see the card again for 90 days. Sign-ups that came from the chat are counted in the **Stats** tab.

## The timely invite

A text bubble next to the chat button, once per session; tapping it opens the chat box.

| Field | Use |
|:---|:---|
| **Invite bubble** | Turn the invite on or off |
| **Text** | The words in the bubble. Built-in text: "Need help? Ask us anything." |
| **When** | After a number of seconds (default 20, 0 to 600) **or** when the visitor scrolls a percentage of the page (default 50, 0 to 100). Whichever comes first. Enter 0 to drop that trigger |
| **Leaving** | **Show when the mouse leaves the page**: computers only, after 5 seconds on the page (on by default) |
| **On tap** | **Open the chat** or **Go to the gift** (one step less; people who already got the gift do not see this invite) |
| **Per page** | One line per page as `where | text`. Where is an address, a page ID (`123`) or a post type (`type:lesson`). `*` means anything, also nothing: `/tour/*` matches `/tour/` too. With or without the language code both match. The first matching line replaces the general text |

An example for **Per page**:

```text
/tours/* | Which tour do you like? Ask me the price
/pricing/ | Not sure which plan? Ask me
```

The **Pulse** or **Shake** effect of the button runs when the invite shows, see [chat button](ho-tro-khach-hang-live-chat-nut). Invites shown and tapped are counted in the **Stats** tab.

## Community

A card that invites visitors into your community. In the chat box it stays a small link so it does not take the place of the gift, the chat and the message; in the channel list it is the last row.

| Field | Use |
|:---|:---|
| **Community card** | Turn the card on or off |
| **Title** | Built-in text: "Join our community" |
| **Second line** | For example "Free: questions, lessons, people like you" |
| **Link** | Empty means your FluentCommunity portal. Without FluentCommunity, enter a page on this site or a full link (a Facebook group, a Zalo community…) |

## Next steps

Pick which pages show the button in [display](ho-tro-khach-hang-live-chat-hien-thi), and check whether the gift and invite work in [stats](ho-tro-khach-hang-live-chat-so-lieu).
