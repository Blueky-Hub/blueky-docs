---
title: Consultation services: working hours and appointment slots
nav_title: Consultations
description: Create one post per consultation service and set working hours, session length, how you meet and topics so guests book appointments without clashes.
---

Each consultation service is one post in the **Consultation appointments** item. You set working hours, session length and how you meet; the booking form shows next to the post content and only offers free time slots, so no two appointments overlap.

## Open the Consultation appointments list

The item is in the **Sales** group of the Blueky sidebar and only shows when the **Consultation appointments** kind is on in [Booking settings](dat-dich-vu-loai-dat-cho). The post type is named **Consultation**.

## How to use it

::: steps
@step One post per service
Add New at the top creates a consultation; its booking form shows by itself.

@step Hours and topics
Set working hours, session length, how you meet (online, office, phone) and topics guests can choose.

@step See the appointments
New appointments appear in the bookings item of the **Sales** group. See [Table and appointment bookings](dat-dich-vu-don-ban-lich).
:::

::: tip Turn features on or off
The Consultation kind has no sub-features to switch; you only tick or untick the whole kind in **Booking settings**.
:::

## The fields of a consultation post

The **Blueky Booking: lịch tư vấn** box (consultation schedule) is split into four tabs. Field labels show in Vietnamese in the editor.

### The Lịch làm việc (Working schedule) tab

| Field | Meaning |
|---|---|
| **Giờ làm việc** (working hours) | One range per line. Default `08:30-11:30` and `13:30-17:00`. |
| **Ngày làm việc** (working days) | Monday to Friday by default. |
| **Thời lượng mỗi buổi (phút)** (session length, minutes) | Default 60, at least 10. |
| **Nghỉ giữa hai buổi (phút)** (break between sessions) | Default 0. The next slot starts after the length plus the break. |
| **Số lịch mỗi khung giờ** (appointments per slot) | 1 means one consultant; 0 means no limit. |
| **Đặt trước tối thiểu (giờ)** (minimum notice, hours) | Default 24. |
| **Nhận đặt xa nhất (ngày)** (furthest booking, days) | Default 30, at most 730. |
| **Ngày nghỉ** (days off) | One date per line as year-month-day. |

### The Form tab

| Field | Meaning |
|---|---|
| **Hình thức** (how to meet) | **Online (video call)**, **At the office**, **By phone**. The first two are on by default. Guests pick one on the form. |
| **Chủ đề cho khách chọn** (topics guests choose from) | One topic per line. Empty means the form does not ask for a topic. |
| **Ghi chú phí** (fee note) | A line shown under the form, for example "Free for the first 30 minutes". |

### The Thông báo (Notifications) and Trả trước (Prepayment) tabs

Same as the Restaurant kind: **Email nhận thông báo**, **Tự xác nhận**, **Chữ trên nút gửi**, **Số tiền trả trước (VND)**, **Giữ chỗ chờ thanh toán (phút)**. Only the **Tính theo** (charged by) choice differs: for consultations it is just **Mỗi lần đặt** (per booking). The full table is in [Restaurants: opening hours, capacity and table booking](dat-dich-vu-nha-hang).

## How the slots are built

On each working day the first slot starts at the opening time of each **Giờ làm việc** line; later slots follow at the session length plus the break, and the last slot must end before closing. With the default 60 minutes, the morning has slots at 08:30, 09:30 and 10:30. Slots too close to the current time (see **Đặt trước tối thiểu**) and days off are not shown to guests.

Next, see what guests fill in at [Table and appointment forms](dat-dich-vu-form-ban-lich).
