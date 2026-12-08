---
title: Use AI and FunnelKit with Sales
nav_title: AI and FunnelKit
description: The MCP abilities that let an AI assistant create and handle payments, products and subscriptions, and the events and merge tags FunnelKit Automations uses.
---

Sales has two ways to automate: let an AI assistant do the work for you through MCP (the AI connection), or let FunnelKit Automations send the subscription emails.

## MCP abilities for an AI assistant

When the site is connected to AI through MCP, the assistant sees 11 Blueky Lite abilities. Their names and descriptions are written in English (they are meant for the AI). Only an account allowed to manage the site (the `manage_options` capability) can use them; actions that cannot be undone with money or access (recording money, cancelling, ending a subscription) are flagged so the AI app asks you first.

| Ability | What it does |
|---|---|
| **Blueky: Get Payment Gateway Settings** (`blueky-lite/get-settings`) | Shows whether SePay is ready, test mode, the code prefix and the webhook URL (the secret key is never returned) |
| **Blueky: List Payments** (`blueky-lite/list-payments`) | Lists payments, filtered by status, content or the source that created them |
| **Blueky: Get Payment** (`blueky-lite/get-payment`) | One payment with its payment link, amounts, status and history |
| **Blueky: Create Payment Request** (`blueky-lite/create-payment`) | Creates a request in VND and returns the link to send to the customer |
| **Blueky: Update Payment** (`blueky-lite/update-payment`) | Mark as paid, cancel, reopen, email the link again, re-run the follow-up actions, simulate paying (test payments only) |
| **Blueky: List Products** (`blueky-lite/list-plans`) | Lists one-time products and recurring plans |
| **Blueky: Save Product** (`blueky-lite/save-plan`) | Creates or updates a product |
| **Blueky: List Subscriptions** (`blueky-lite/list-subscriptions`) | Lists subscriptions, filtered by plan, user, source or status |
| **Blueky: Get Subscription** (`blueky-lite/get-subscription`) | One subscription with its customer link, price, end date, periods paid and history |
| **Blueky: Create Subscription** (`blueky-lite/create-subscription`) | Starts a subscription from a plan or with your own terms |
| **Blueky: Update Subscription** (`blueky-lite/update-subscription`) | Cancel renewal, turn it back on, end now, mark a period paid, bill the next period, email the link again, change the end date, run the due-date check |

An example request: "Create a payment request for 500,000 dong for Lan, for a tour deposit, and give me the link". The abilities exist only when the site runs the WordPress Abilities API; if the assistant sees none, check the ability on/off settings on the site.

::: caution Check before you let AI record money
"Mark as paid" and "end a subscription" change real money and real access. Read what the AI is about to do before you agree.
:::

## FunnelKit Automations

When the FunnelKit Automations plugin is running, Blueky Lite adds an event source named **Blueky Lite** (group Blueky) to the automation builder:

| Event | Runs when |
|---|---|
| **Subscription created** | A subscription is created (sign-up form, payment request, quote) |
| **Renewal payment due soon** | The next period's payment is created, a few days before the due date (the **Bill before due** setting) |
| **Subscription period paid** | Each time a period is paid, the first one included |
| **Subscription status changed** | A subscription becomes the status you choose: overdue, suspended, renewal cancelled, ended… |

In an automation's email or SMS, use the **Blueky subscription** merge tag group:

| Merge tag | What it holds |
|---|---|
| `{{blueky_sub_title}}` | Subscription name |
| `{{blueky_sub_price}}` | Price per period |
| `{{blueky_sub_end}}` | Valid until / due date |
| `{{blueky_sub_status}}` | Subscription status |
| `{{blueky_sub_periods}}` | Periods paid |
| `{{blueky_sub_pay_url}}` | Payment link (bank QR) |
| `{{blueky_sub_pay_amount}}` | Amount to pay now |
| `{{blueky_sub_manage_url}}` | Manage subscription link |

To let FunnelKit send instead of Blueky Lite, open the Settings tab, go to the **Subscriptions** card, choose **Sent by FunnelKit Automations** in **Subscription emails**, then **Save**. Blueky Lite stops sending the subscription emails (new, renewal, due, suspended, ended); payment receipts are still sent by Blueky Lite. The default emails are listed in [What customers get](ban-hang-khach-nhan-gi).

## Next step

The **Subscription emails** option is in [Sales settings](ban-hang-cai-dat). To understand the statuses the events follow, see [Manage subscriptions](ban-hang-thue-bao). If a bot makes FunnelKit email abandoned-cart reminders to junk addresses, see [Stop bot spam triggering abandoned-cart emails](email-chan-spam-gio-bo-do).
