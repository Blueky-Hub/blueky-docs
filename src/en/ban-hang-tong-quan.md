---
title: Sales overview: take payments by bank QR code
nav_title: Overview
description: Sales (Blueky Lite) lets a site without WooCommerce take VietQR payments, confirms them when money arrives, and adds products, subscriptions and customers.
---

Sales is the feature group of the Blueky Lite addon: you create a payment request, send the link, the customer scans a VietQR code in a banking app, and the payment turns to **Paid** by itself when the money arrives. You do not have to press anything.

## What Sales does

Blueky Lite takes bank transfers through SePay. Every payment has its own code (a prefix plus a number). The customer transfers money with that code in the transfer content, SePay reports it to your site, and the site matches the code and records the money.

On top of that you get:

- **Products**: sold once or billed every period, with a shortcode you paste into a page so customers buy or subscribe themselves.
- **Subscriptions**: recurring payments that create the renewal payment before it is due, email the customer, and suspend the subscription when it is overdue.
- **Customers**: a list of customers built from every payment and subscription.
- **Bank transfers**: a log of the money SePay reported, so you can see why a payment did not match.
- **MCP abilities**: so an AI assistant can create and handle payments for you.

::: caution For sites without WooCommerce only
Blueky Lite cannot be activated while the site runs WooCommerce (the message is **Not for WooCommerce sites**). If you turn WooCommerce on later, the addon switches itself off on the next admin page load and shows a notice. Existing payments and settings are kept. A site with WooCommerce takes payments with a WooCommerce payment method.
:::

## What you need

- A Blueky **License Key** entered in Blueky → License Key, then the addon installed from Blueky → Addon store. Without a key the addon cannot be activated.
- A SePay account (my.sepay.vn) with your receiving bank linked.
- Amounts in Vietnamese dong (VND).

## The screens in Sales

Go to Blueky → Sales. The **Payments** screen has a row of tabs; **Products** and **Customers** are separate entries in the same group and also appear in that row.

| Tab or entry | Use it to | Guide |
|---|---|---|
| Payments | See, filter and handle each payment | [Manage payments](ban-hang-thanh-toan) |
| New request | Create a one-time payment or a subscription | [Create a payment request](ban-hang-tao-yeu-cau) |
| Bank transfers | See the money SePay reported | [Check bank transfers](ban-hang-giao-dich) |
| Subscriptions | Follow recurring billing | [Manage subscriptions](ban-hang-thue-bao) |
| Products | Define what you sell, get shortcodes | [Products and shortcodes](ban-hang-san-pham) |
| Customers | See customers and what they bought | [Customers](ban-hang-khach-hang) |
| Settings | Connect SePay, test mode, recurring billing | [Sales settings](ban-hang-cai-dat) |

## Where to start

::: steps
@step Connect SePay
Follow [Connect SePay](ban-hang-ket-noi-sepay): press **Connect SePay**, or fill in bank, account number and holder by hand, then tick **Take QR bank transfers**.

@step Try it without real money
Turn on **Test mode** in [Sales settings](ban-hang-cai-dat), create a request and press the simulate button on the payment page.

@step Create a real request
Turn test mode off, then [create your first payment request](ban-hang-tao-yeu-cau) and send the link to a customer.
:::

## Go further

::: cards 2
- [Manage payments](ban-hang-thanh-toan) {receipt} — Filter, open details, mark as paid
- [What customers get](ban-hang-khach-nhan-gi) {mail} — The payment page and emails customers see
- [Products and shortcodes](ban-hang-san-pham) {package} — Let customers buy on a page
- [AI and FunnelKit](ban-hang-ai-funnelkit) {bot} — MCP abilities and automated emails
:::
