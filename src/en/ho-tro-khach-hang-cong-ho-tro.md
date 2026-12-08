---
title: Support portal: where customers send and follow tickets
nav_title: Support portal
description: The support portal is a standalone page where customers send requests and read replies. Set its address, colour and entry points from the shop or community.
---

The support portal is a standalone page on your site where customers log in, send requests and follow replies. It does not use the theme header and footer, so it looks the same on a WooCommerce site, a FluentCommunity site or one with only Blueky Lite.

## Settings in the Support portal tab

Open Blueky → Settings → **Support settings**, tab **Support portal**.

| Option | Default | Note |
|:---|:---|:---|
| **Address** | `support` | The portal address, for example `your-domain/support/`. After you change it, Blueky refreshes the address by itself |
| **Colour** | The primary colour of the Brand profile | Enter a code like `#2563eb`. Leave it empty to use the brand colour |
| **Log-in help** | Empty | The docs page for the "Can't log in? See the guide" link on the log-in screen. With Blueky Languages it opens the translation in the language being viewed. Empty is the Blueky Docs home page; with no Blueky Docs there is no link |

## How customers reach the portal

- **WooCommerce**: My Account gets a **Support** item by itself, and the order details page has a **Need help with this order?** button that opens the request form with that order already chosen.
- **FluentCommunity**: add a link to the portal in the community menu.
- Any site: put the link `your-domain/support/` in a menu, an email or a page button. The **View support portal** button in the top bar of the [Tickets page](ho-tro-khach-hang-xu-ly-phieu) opens the portal so you can try it.

## What customers see

::: steps
@step The log-in screen
A visitor who is not logged in sees **Log in to get support**. The Gmail button shows only when the site has FluentAuth with Google log-in turned on; there is always an email or username field, a password, **Remember me**, **Forgot password?** and **Create an account**.

@step The portal home
A greeting **Hi …, how can we help?**, the **Send a support request** button, and a **Read the guides** button when the Blueky Docs addon is on. Three tiles, **Open**, **Replied** and **Completed**, double as filters, above the list of requests.

@step The sidebar
The **Support** group holds **My requests** and **Send a support request**. The links part has **My orders** and **My account** (with WooCommerce), **Community** (with FluentCommunity) and **Back to site**, with a log-out button at the bottom.
:::

Customers follow the steps in the [guide to sending a request](ho-tro-khach-hang-khach-gui-yeu-cau).

## Limits and protection

- Someone who does not qualify (with **Only customers** on) sees "Support tickets are for customers", with the conditions: placed an order, made a payment or joined the community. Change it in [ticket rules](ho-tro-khach-hang-quy-tac-phieu).
- One customer can send at most 10 tickets per hour and 20 replies per hour. Staff replies are not limited.
- Ten failed log-ins mean a 15 minute wait. Too many log-in attempts from one IP address are also blocked for 15 minutes.
- When you open the portal at an address with a language code, for example `/vi/support/`, every link, the **Cancel** button and the page you return to after logging in keep that language.
- The portal is never cached, because its content changes with the viewer.

::: note Ticket or request
Staff see "ticket" while the customer portal says "request" for the same thing: **My requests**, **Send a support request**, **Request** (the number column). The detail page still has the title **Ticket #number**.
:::

## Next steps

Choose which emails customers get in [notification emails](ho-tro-khach-hang-email-thong-bao), or let visitors chat on the site with [Live chat](ho-tro-khach-hang-live-chat-tong-quan).
