---
title: Food orders: follow and update each order
nav_title: Food orders
description: Follow today's food orders, see dishes, table, how they are received and the note, then click Preparing, Done or Cancel on each order. Needs WooCommerce.
---

The **Food orders** screen is a tracking board for the kitchen and the counter: every order guests place from a restaurant menu, newest first. It needs WooCommerce, because food orders are WooCommerce orders.

## Open the screen

Go to **Blueky → Sales → Restaurants → Food orders**. The item only shows when WooCommerce is running and the **Food ordering** feature is on. The user needs permission to view WooCommerce orders. On the **Overview** a card sums up today's orders and the ones waiting to be prepared.

## How to use it

::: steps
@step Watch today's orders
Keep this page open; the **Today** list refreshes every minute.

@step Read the order
Check dishes, dine-in table, pick-up or delivery, and the customer's note.

@step Start cooking
Click **Preparing** under the status so staff know it is in progress.

@step Finish the order
Click **Done** when served or handed over, or **Cancel** if needed.

@step Look back
Click **All** to see orders from earlier days.
:::

::: tip Open the full order
Click the order number to open the full order in WooCommerce with payment details.
:::

## The columns

| Column | Content |
|---|---|
| **Order** | Order number and time placed (with the date on the All tab) |
| **How** | For example "Dine in · table 5 · restaurant name" |
| **Dishes** | Quantity and dish name, with the guest's note if any |
| **Customer** | Full name and phone number |
| **Total** | Order total and payment method |
| **Status** | The WooCommerce status label and the buttons to change it |

The **Today** tab lists orders from the start of the day in the site's time (up to 200); the **All** tab loads the latest 100. Label colours: green is preparing, yellow is waiting, blue is done, red is cancelled or failed.

## The status buttons

| Button | Moves the order to this WooCommerce status |
|---|---|
| **Preparing** | Processing |
| **Done** | Completed |
| **Cancel** | Cancelled |

Each button only shows when the order is not already in that status; a finished order has no **Preparing** button. After a change the screen says **Updated.** and adds an order note "Changed in Food orders." to the WooCommerce order. Whether the customer gets an email depends on your WooCommerce email settings.

When there are no orders, the screen says **No food orders today.** or **No food orders yet.** (All tab).

See [Food ordering](dat-dich-vu-goi-mon) to set up the menu, and [How payment works and what it needs](dat-dich-vu-thanh-toan) about payment.
