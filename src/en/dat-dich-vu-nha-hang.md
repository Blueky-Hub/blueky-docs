---
title: Restaurants: opening hours, capacity and table booking
nav_title: Restaurants
description: Create one post per restaurant or branch and set opening hours, time step, capacity and maximum party size so the table form only shows times with room.
---

Each restaurant or branch is one post in the **Restaurants** item. You enter opening hours and capacity once, and the table booking form shows next to the post content by itself, offering only the times that still have room.

## Open the Restaurants list

The **Restaurants** item is in the **Sales** group of the Blueky sidebar, and only shows when the **Restaurant** kind is on in [Booking settings](dat-dich-vu-loai-dat-cho). **Food orders** is a sub-item of **Restaurants**. When the site only has the Restaurant kind on, the booking item folds in here too, named **Table bookings**.

## How to use it

::: steps
@step One post per restaurant
Add New at the top creates a restaurant; its table booking form shows by itself.

@step Hours and capacity
In the restaurant post, set opening hours, days, days off and guests per time slot.

@step See the bookings
New table bookings appear in the bookings item of the **Sales** group. See [Table and appointment bookings](dat-dich-vu-don-ban-lich).
:::

::: tip Turn features on or off
In **Booking settings** you switch **Table booking** and **Food ordering** separately. A restaurant that only takes food orders should have **Table booking** off: the table form is then hidden.
:::

## The fields of a restaurant post

The **Blueky Booking: đặt bàn** box (table booking) is split into four tabs. Field labels show in Vietnamese in the editor.

### The Giờ nhận khách (Opening times) tab

| Field | Meaning |
|---|---|
| **Giờ mở cửa** (opening hours) | One range per line, for example `10:00-14:00` and `17:00-22:00`. Default `10:00-22:00`. The last bookable slot is closing time minus one **Bước giờ** (time step). |
| **Ngày mở cửa** (open days) | The weekdays that take guests, the whole week by default. |
| **Bước giờ (phút)** (time step, minutes) | 15, 30 or 60 (default 30): the gap between two times guests can pick. |
| **Đặt trước tối thiểu (giờ)** (minimum notice, hours) | Default 2. |
| **Nhận đặt xa nhất (ngày)** (furthest booking, days) | Default 60, at most 730. |
| **Ngày nghỉ** (days off) | One date per line as year-month-day, for example `2027-01-28`. |

### The Khách (Guests) tab

| Field | Meaning |
|---|---|
| **Số khách tối đa mỗi lần đặt** (maximum party size) | Default 20. |
| **Sức chứa mỗi khung giờ (khách)** (capacity per time slot) | 0 means no limit. A full slot is hidden from the form. |
| **Hỏi số trẻ em** (ask for children) | On by default. |
| **Ghi chú tuổi trẻ em** (child age note) | Default "under 6". |

### The Thông báo (Notifications) and Trả trước (Prepayment) tabs

These two tabs are the same for restaurants and consultation services.

| Field | Tab | Meaning |
|---|---|---|
| **Email nhận thông báo** (notification email) | Notifications | New bookings are sent here; several emails separated by commas. Empty means the site admin email. |
| **Tự xác nhận** (auto-confirm) | Notifications | On: a booking with room is confirmed straight away. Off (default): it stays **Awaiting confirmation** for you to confirm. |
| **Chữ trên nút gửi** (submit button text) | Notifications | Empty uses the default text for the kind. |
| **Số tiền trả trước (VND)** (prepayment amount) | Prepayment | 0 means no prepayment. Above 0: after sending the form the guest is taken to a QR payment page, and the booking confirms itself once paid in full. Needs Blueky Lite on. |
| **Tính theo** (charged by) | Prepayment | **Mỗi lần đặt** (per booking), or **Mỗi khách (chỉ nhà hàng)** (per guest, restaurants only). |
| **Giữ chỗ chờ thanh toán (phút)** (hold while waiting for payment, minutes) | Prepayment | From 5 to 1440, default 30. If unpaid when time is up, the booking cancels itself and the slot is released to other guests. |

For how money is collected, see [How payment works and what it needs](dat-dich-vu-thanh-toan).

## Menu and food ordering

The **Blueky Booking: gọi món** box (food ordering) adds **Thực đơn** (menu), **Hình thức nhận món** (how guests receive food) and **Ghi chú dưới giỏ hàng** (note under the cart); see [Food ordering](dat-dich-vu-goi-mon).

Next, see what guests fill in at [Table and appointment forms](dat-dich-vu-form-ban-lich).
