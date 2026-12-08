---
title: Table and appointment forms for guests
nav_title: Guest forms
description: See what guests fill in on the table or consultation form, how it only shows free times, the spam limits and how to place it with the bk_reservation shortcode.
---

The table and appointment forms let guests pick a date and time and leave their contact details. The form only shows times that still have room, checks the room again on sending, and if you turn on prepayment it sends the guest to a QR page to hold the place.

## Where the form appears

- **Restaurant** and **Consultation** posts show the form in the right-hand column under the heading **Book a table** or **Book an appointment**. On a phone the form sits under the content.
- To place the form elsewhere, use the shortcode `[bk_reservation id="123"]`, where `id` is the ID of the restaurant or service post. If the shortcode is in the post content, the form does not show a second time.
- A restaurant with the **Table booking** feature off shows no form.
- Administrators see a note if the chosen post is not a restaurant or service that is switched on; guests see nothing.

## The fields guests fill in

| Field | Used for | Notes |
|---|---|---|
| **How would you like to meet?** | Consultations | Required, chosen from the ways you switched on |
| **Topic** | Consultations | Only shown when you entered topics |
| **Date** | Both | Required. From today up to the **Nhận đặt xa nhất** (furthest booking) number of days |
| **Time** | Both | Required. Pick the date first and the form lists the free times; a day with none says **No free time on this day** |
| **Adults**, **Children** | Table booking | Party size within **Số khách tối đa mỗi lần đặt** (maximum party size); **Children** only shows when you ask for children |
| **Full name**, **Phone**, **Email** | Both | Required |
| **Notes** | Both | Up to 500 characters, with a counter |
| Consent tick box | Both | Required: agree to the privacy policy and terms. Links to the policy page if the site has one set |

If you enter a **Ghi chú phí** (fee note, consultations) or turn on prepayment, an information line shows above the submit button, for example the prepayment amount and that payment is by QR.

## After the guest sends it

::: steps
@step Checks
The form checks name, phone, email, party size, consent and that the time still has room. It keeps what the guest typed when there is an error.

@step The booking is created
The booking is **Awaiting confirmation**. If you turned on **Tự xác nhận** (auto-confirm) and no prepayment is needed, it is **Confirmed** straight away.

@step Prepayment (if any)
The guest is taken to a QR payment page. Paid in full, the booking confirms itself. If the hold runs out unpaid, the booking cancels itself and the time is released.

@step Emails go out
The guest gets a "We received your … request" email (with the payment link if there is one) and you get a new-booking email. See [Emails sent](dat-dich-vu-email).
:::

The submit button reads **Book and pay** with prepayment, **Send table request** for restaurants and **Book an appointment** for consultations. Change it in the **Chữ trên nút gửi** (submit button text) field.

## Spam limits

- Each IP address can send at most 6 times per hour.
- Each IP, email or phone number can have only 3 bookings awaiting confirmation for dates from today on. A prepaid booking whose hold has run out does not count.
- Each email address can send at most 6 bookings per hour, so switching IP does not allow bulk sending.
- The whole site accepts at most 300 public table and appointment bookings per day.
- Administrators are exempt from these limits.
- A hidden field labelled **Leave this field empty** catches robots: anyone who fills it in does not create a booking.
- Two guests sending at the same moment for the same day are handled one after the other, so nobody takes the last place twice.

A guest over the limit sees **Too many attempts. Try again later or call us.** Other messages are in [Fixing booking messages](dat-dich-vu-su-co).

Next, manage the bookings in [Table and appointment bookings](dat-dich-vu-don-ban-lich).
