---
title: Edit the Tour fields in ACF
nav_title: Fields in ACF
description: Move the three Tour field groups into ACF to rename, reorder and add or remove fields without addon updates overwriting them, or go back to the default.
---

By default the addon's own code holds the three Tour field groups, so an addon update can change them. The **Tour fields** section lets you move the groups into ACF: from then on you can edit freely and addon updates no longer overwrite your changes.

## The three field groups

| Group | Where it appears | What is in it |
|---|---|---|
| **Blueky Tour Booking** | Product edit page (with WooCommerce) or the tour post (without) | Price, dates and guests, pick-up, extras, extra payment. See [Prices, dates, pick-up and extras](dat-dich-vu-tour-gia). |
| **Blueky: booking form** | Right column of the tour post, only on sites with WooCommerce | The **Form đặt tour** field that picks the tour product. |
| **Blueky: tour details** | Under the tour post title | The tour page content. See [Tour posts and the tour page](dat-dich-vu-tour-bai-tour). |

The section only shows when the Tours kind is on and the ACF plugin is installed; without ACF it says **Needs the ACF plugin**.

## How to use it

::: steps
@step Open Booking settings
Scroll to **Tour fields**. The **Edited in** column shows whether each group is held by **Addon code** or **ACF (open)**.

@step Click Edit in ACF
The addon copies the groups into your site's ACF. Click **ACF (open)** to open a group in ACF.

@step Adjust the group
Change labels, order, tabs, hints, defaults and widths freely. The group edit screen shows a note that links back to Booking settings.

@step Handle new fields from updates
When the addon adds new fields, the section shows **The new addon version has new fields: …** with two buttons: **Add to group** or **Skip**. The addon never inserts fields into your group by itself.
:::

## Important limits

- **System fields keep their name and type when saved**, because price calculation reads exactly those names. You can change labels, order, tabs, hints and defaults freely.
- **Deleting a system field switches that feature off** for the tour.
- Switching a payment option on or off in Booking settings still adds or removes its fields in the group ACF holds.
- If a group in ACF is moved to the trash, the addon uses its code version again so tours do not lose their fields.

## Going back to the default

The **Back to default** button replaces **Edit in ACF** while ACF holds a group. Clicking it asks you to confirm, then deletes the copies in ACF and uses the addon's default groups again. Your changes to the groups are lost; values already entered on tours are kept.

::: note Labels show in Vietnamese
Group names and field labels for Tours are fixed Vietnamese strings with no English version yet. You can relabel them in any language inside ACF.
:::

Next, see what guests see in [The tour booking form](dat-dich-vu-tour-form) or go back to [Switch on booking kinds](dat-dich-vu-loai-dat-cho).
