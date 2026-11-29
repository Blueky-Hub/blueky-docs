---
title: Food ordering: a menu with a cart for restaurants
nav_title: Food ordering
description: Pick the product categories that form a restaurant's menu, enable dine-in, pick-up or delivery, and let guests order and pay through WooCommerce.
---

Food ordering turns a restaurant post into a menu with a cart: guests pick dishes, choose dine-in, pick-up or delivery, then pay on the WooCommerce checkout. This feature needs WooCommerce running; dishes are WooCommerce products and menu sections are product categories.

## Requirements

- WooCommerce installed and running. Without it the **Food ordering** feature does not work and the **Food orders** screen is absent.
- The **Restaurant** kind is on and the **Food ordering** feature is ticked in [Booking settings](dat-dich-vu-loai-dat-cho).
- Your dishes already exist in WooCommerce, placed in the product categories you use as menu sections (for example Coffee, Snacks).

## How to use it

::: steps
@step Create the dishes in WooCommerce
Each dish is a product, placed in a product category. Products with variations (size, toppings) let guests choose when adding to the cart.

@step Choose the menu for the restaurant
Open the restaurant post, the **Blueky Booking: gọi món** box, the **Thực đơn (danh mục sản phẩm)** (menu, product categories) field and tick the categories. Each category is a menu section, shown in order.

@step Choose how guests receive food
The **Hình thức nhận món** field: **Dine in**, **Pick up**, **Delivery**. All three are on by default.

@step Add a note under the cart (optional)
For example "Delivery within 3 km, free from 200,000 VND".

@step Publish the post
The menu shows at the end of the restaurant post. Leave the menu field empty and no menu shows.
:::

::: tip Scan a QR code at the table
Add `?ban=5` to the restaurant page address so that after scanning, guests get **Dine in** and table 5 chosen for them. Print a QR code per table with its own number.
:::

## Placing the menu on another page

Use the shortcode `[bk_menu id="123"]` (the ID of the restaurant post). If the shortcode is in the post content, the menu does not show a second time at the end of the post.

## What guests see

| Part | Content |
|---|---|
| **Menu sections** | A bar to jump between categories |
| **Search the menu** | A search box over the menu |
| The **+** button on each dish | Adds it to the cart; a dish with variations opens a dialog with an **Add to cart** button. A dish out of stock shows **Sold out** |
| **Your cart** | The dishes, quantity buttons, a **Remove** button, and **Your cart is empty** when empty |
| **Table number** | A required field when **Dine in** is chosen |
| **Coupon code** | A field and an **Apply** button; the code is a WooCommerce coupon |
| **Checkout** | Goes to the WooCommerce checkout |

On a phone a **View cart** bar stays fixed at the bottom. The cart is a real WooCommerce cart, so payment gateways and coupons work as usual, and prices are always worked out on the server.

When the order is created, how guests receive food, the table number and the restaurant are saved on it. A **Food order** line shows on the order in the admin, in WooCommerce emails and on the thank-you page. Only an order with at least one dish from the restaurant's menu is marked as a food order.

Next, follow orders in [Food orders](dat-dich-vu-don-goi-mon) and see [Restaurants: opening hours, capacity and table booking](dat-dich-vu-nha-hang).
