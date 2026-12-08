---
title: Tour posts and the tour page
nav_title: Tour posts
description: Create one post per tour and fill in the overview, itinerary, inclusions and FAQ so Blueky builds the tour page with the booking form on the right.
---

Each tour is one post in the **Tours** item. Fill in the structured fields (overview, quick facts, itinerary, inclusions, photos and FAQ) and Blueky builds the tour page for you, with no blocks to write. The booking form shows in the right-hand column.

## Open the Tours list

The **Tours** item is in the Blueky sidebar, in the **Content system** group, grouped with **Posts**. The add button in the top bar opens the editor for a new tour. The item only exists when the **Tours** kind is on in [Booking settings](dat-dich-vu-loai-dat-cho).

If your site already has a `tour` post type (for example one made in ACF), Blueky uses it; if not, the addon creates one.

## How to use it

::: steps
@step One post per tour
Click the add button in the top bar to open the editor for a new tour.

@step Set the prices
In the tour, fill in the price per group size, child prices and extras; the booking form uses these prices. See [Prices, dates, pick-up and extras](dat-dich-vu-tour-gia).

@step Start times and pick-up
Add start times and pick-up points so guests can choose them when booking.

@step Extra payment
Payment options switched on in Booking settings (fixed deposit, seasonal prices, surcharges…) get their own tab in the price fields.

@step Publish
The booking form shows on the tour page once the post is published.
:::

::: tip Want different fields?
Go to **Booking settings → Tour fields → Edit in ACF**. See [Tour fields](dat-dich-vu-tour-truong-nhap).
:::

## The tour content box

The **Blueky: tour details** box sits just under the post title and has five tabs. Anything you also write in the editor shows after this part.

| Tab | Fields |
|---|---|
| **Tổng quan** (Overview) | **Giới thiệu** (a few opening sentences, a line break starts a new paragraph), **Điểm nổi bật** (highlights, one per line) |
| **Thông tin nhanh** (Quick facts) | **Thời lượng** (duration), **Độ khó** (difficulty: Easy, Moderate, Challenging, Hard), **Số khách** (group size), **Giờ khởi hành** (start time), **Ngôn ngữ** (languages), **Điểm hẹn** (meeting point), **Link bản đồ** (map link) |
| **Lịch trình** (Itinerary) | **Lịch trình**: each stop has a time, a title and a description |
| **Bao gồm** (Inclusions) | **Đã bao gồm** (included), **Không bao gồm** (not included), **Cần mang theo** (what to bring), one per line |
| **Ảnh & hỏi đáp** (Photos and FAQ) | **Bộ ảnh** (gallery), **Hỏi đáp** (questions and answers) |

Without ACF PRO the last three are one-line-per-item text boxes: the itinerary takes `Time | Title | Description` per line, the FAQ takes `Question | Answer` per line, and the gallery is a list of image IDs separated by commas.

FAQ rows that have both a question and an answer are also published as FAQ data for Google (up to 10 pairs). A password-protected tour publishes none.

## How the tour page looks

On the tour page, content built from the fields is on the left and the **Book this tour** form is on the right, and it follows you as you scroll. On a phone the two stack.

On a site with WooCommerce, a tour post (the separate post type) needs a tour product linked to show the form: choose it in the **Blueky: booking form** box, in the **Form đặt tour** field in the right column. Leave it empty and no form shows. You can use the shortcode `[bk_booking product="ID"]` inside the post instead. See [The tour booking form](dat-dich-vu-tour-form). A site without WooCommerce needs nothing to be linked: prices live on the tour post itself.

::: note Box names are not translated yet
Box names, tabs and field labels for Tours show in Vietnamese in the editor, even on an English site.
:::

Next, enter prices in [Prices, dates, pick-up and extras](dat-dich-vu-tour-gia).
