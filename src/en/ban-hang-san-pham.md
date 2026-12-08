---
title: Products and shortcodes for customers to buy
nav_title: Product shortcodes
description: Define products sold once or every period, then place the [bk_buy] or [bk_subscribe] shortcode on a page so customers buy or subscribe and pay by QR.
---

The **Products** entry (Blueky → Sales → Products) is where you define what you sell: a name, a price, and whether it is sold once or billed every period. Once a product exists, you place its shortcode on a page so customers buy it themselves, or pick it when you create a request for one customer.

## How to use it

::: steps
@step Add a product
Press **Add product**, enter a name and a price, and choose whether it is sold once or every period.

@step Recurring options
For a recurring product: period, number of periods, one-time fee, trial, access while paid.

@step Sell on a page
Copy the **Shortcode** into a Shortcode block on a page: customers buy or subscribe right there.

@step Or bill one customer
In [Create a payment request](ban-hang-tao-yeu-cau) or a quote, pick the product to fill in the name and price.
:::

::: tip
Changing a price does not change payments or subscriptions already made.
:::

## The product list

It has the filters **All products**, **One-time**, **Recurring** and an **Add product** button. The columns:

| Column | What it shows |
|---|---|
| **Product** | The name, with its short description |
| **Type** | **One-time** or **Recurring** |
| **Price** | The price; a recurring product shows the price per period and the access it gives |
| **Customers** | One-time: paid purchases. Recurring: active subscriptions |
| **Shortcode** | The code to paste on a page, for example `[bk_buy product="12"]` or `[bk_subscribe plan="12"]` |
| **Status** | **On sale** or **Not on sale** |

## The product form

| Field | What it does |
|---|---|
| **Type** | **One-time**: the customer pays once. **Recurring**: a payment link every period, renewed when paid |
| **Name** | Required |
| **Short description** | Shown in the list |
| **Price (VND)** | For a recurring product, the price of each period |
| **Every** | Every N days, weeks, months or years (1 to 365). Recurring only |
| **Number of periods** | 0 means until cancelled (up to 999) |
| **One-time fee** | Added to the first period only, for example a setup fee |
| **Free trial (days)** | Days of free trial (0 to 365) |
| **Gives role** | The customer gets an account and this role while the subscription is active; it is removed when it ends. **— No account needed —** for a service without an account |
| **On sale** | Tick **Customers can buy it on the site** |

Press **Save product**. The **Delete** button asks again; payments and subscriptions already made are kept. Other addons can add their own fields to the recurring product form.

::: caution Low-privilege roles only
The **Gives role** list leaves out administrators and every role with admin-level capabilities (editing code, managing users, exporting or importing content…). A subscription removes only a role it added itself, and keeps it if the customer has another active subscription with the same role.
:::

## Shortcodes on a page

Paste the code into a **Shortcode** block:

- `[bk_buy product="ID"]`: a buy form for a one-time product, with a **Buy now** button.
- `[bk_subscribe plan="ID"]`: a sign-up form for a recurring product, with a **Subscribe** button (or **Start free trial** when it has a trial). It shows the price, the one-time fee and the trial days.

Both accept `button="…"` to change the button text. Using the wrong one is harmless: the site shows the right form for the product type. The form asks for **Full name**, Email and **Phone**; after sending, the customer is taken to the payment page (or the subscription page when there is a trial). Administrators see a notice when the product does not exist or is **Not on sale**; customers see no form.

Limits and protection:

- Each IP address can try 10 times an hour and each email 5 times an hour; beyond that the form says "Too many attempts. Try again later.".
- Each email or account gets a free trial of a product once; after that the first period is billed straight away. A Gmail address written with or without dots (`a.b@gmail.com` and `ab@gmail.com`) counts as one email.
- Products with a role: if the email already has an account, the customer must log in to subscribe. If the site has "Anyone can register" turned off, a new customer gets an account only after the first period is paid, and must log in first to take a trial.

## Next step

See the subscriptions customers just started in [Manage subscriptions](ban-hang-thue-bao) and the buyers in [Customers](ban-hang-khach-hang). To see what customers get after sending the form, read [What customers get](ban-hang-khach-nhan-gi).
