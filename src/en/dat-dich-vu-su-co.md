---
title: Fixing common booking messages
nav_title: Common issues
description: Seeing an error on the tour form, table form, food ordering or Quotes screen? See the real cause of each message and the steps that fix each case.
---

This page collects the messages guests or you may meet when using Blueky Booking, each with its cause and how to fix it. Messages are written exactly as they appear on screen.

## The tour form says there is no price table

Message (only administrators see it, and it always shows in Vietnamese): **Blueky Tour Booking: sản phẩm chưa có bảng giá tour.** (the product has no tour price table yet) or **bài tour chưa có bảng giá.** (the tour post has no price table).

**Cause:** the product or tour post has no private-tour price table and the group price is 0.

1. Open the tour product (site with WooCommerce) or the tour post (site without), the **Giá** (Price) tab of the **Blueky Tour Booking** box.
2. Enter at least one **Tour riêng** (private tour) tier or a **Ghép đoàn: giá / người lớn** (group price).
3. Save and reload the tour page. See [Prices, dates, pick-up and extras](dat-dich-vu-tour-gia).

## A guest sees Your session expired

Message: **Your session expired. Reload the page and try again.**

**Cause:** the form's security code expired, usually because the guest left the page open for a long time. The guest reloads the page and sends again. If it repeats for every guest, check whether a cache plugin keeps the tour page for too long; the form already fetches a fresh code when the guest starts typing, so this is rare.

## A date is full or many people are booking

Message: **This date is full. Choose another date.**, **Only N seats left for this date.** or **Many people are booking this date right now. Try again in a minute.**

**Cause:** the tour is full according to **Chỗ mỗi chuyến** (seats per departure), or two people are booking the same date at once. The guest picks another date or tries again in a minute. To take more guests, raise **Chỗ mỗi chuyến** in the **Ngày & số khách** tab.

## A guest sent too many times

Message: **Too many attempts. Try again later or contact us.** (tour) or **… Try again later or call us.** (tables, appointments)

**Cause:** one IP sent more than 6 times in an hour, one email sent more than 6 bookings in an hour, one IP, email or phone number already has 3 bookings awaiting confirmation, or the whole site has already received 300 public bookings today. Confirm or cancel the pending bookings in [Table and appointment bookings](dat-dich-vu-don-ban-lich), or let the guest try again later.

## A table time is no longer available

Message: **That time is fully booked. Pick another time.** or **That date or time is not available. Pick another one.**

**Cause:** the slot has reached **Sức chứa mỗi khung giờ** (capacity per slot), or the date and time the guest chose falls outside opening hours, on a day off, or too close to now under the minimum notice. The guest picks another time; you check the time fields in [Restaurants](dat-dich-vu-nha-hang) or [Consultation services](dat-dich-vu-tu-van).

## The payment page would not open

Message: **We couldn't open the payment page. Contact us and we'll help.**

**Cause:** the form accepted a booking with prepayment but Blueky Lite could not create the payment; the booking is cancelled. Check that Blueky Lite is on and has a payment provider, then ask the guest to book again. See [How payment works and what it needs](dat-dich-vu-thanh-toan).

## The menu does not show

Message (shown to people who can edit posts): **Blueky Booking: food ordering is off or WooCommerce is missing.** or **Choose the menu categories on this restaurant (field "Menu").**

**Fix:** switch WooCommerce on, tick the **Food ordering** feature in [Booking settings](dat-dich-vu-loai-dat-cho), then open the restaurant post and tick the categories in the **Thực đơn (danh mục sản phẩm)** field. See [Food ordering](dat-dich-vu-goi-mon).

## The table form does not show

Message (shown to people who can edit posts): **Blueky Booking: choose a restaurant or consultation post that is switched on.**

**Fix:** the shortcode `[bk_reservation id="…"]` points at a post that is not a restaurant or consultation, or that kind is off. Correct the `id`, or switch the kind on in Booking settings. A restaurant with **Table booking** off also shows no form.

## The bookings calendar is empty

Message: **WooCommerce is not active, so tour orders cannot be listed.** An empty calendar then does not mean there are no bookings. Switch WooCommerce on, or view tour orders on the bookings screen if the site does not use WooCommerce. See [The bookings calendar](dat-dich-vu-tour-lich).

## A quote would not send

Message: **Add the customer email first.** (no email) or **The email could not be sent. Check the site mail settings (SMTP).**

Fill in the email in the **Customer** block, or set up the site's mail sending. If it still will not send, copy the link from the **Customer link** block and send it by Zalo or WhatsApp, then click **Mark as sent**. See [Writing quotes and invoices](dat-dich-vu-bao-gia-soan).

## Getting more help

When you report a problem, note the message text, the page where it happened, the booking kind, whether the site has WooCommerce and whether Blueky Lite is on. Start again from [What Blueky Booking is and where to start](dat-dich-vu-tong-quan) if you need to recheck the requirements.
