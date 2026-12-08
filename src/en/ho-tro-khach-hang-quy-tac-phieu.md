---
title: Ticket rules, attachments and email privacy
nav_title: Ticket rules
description: Set who may send tickets, the days until auto-complete, attachment types and size, and hide email addresses from spam-harvesting bots.
---

Three tabs in Support settings control how tickets run: **Tickets** (general rules), **Attachments** (types and size) and **Email privacy** (against spam-harvesting bots). Open them in Blueky → Settings → **Support settings**, and press **Save** once for all tabs when you are done.

## The Tickets tab

| Option | Default | What it does |
|:---|:---|:---|
| **Default administrator** | First administrator | Gets tickets when a department has no staff |
| **Only customers** | On | On: only people with a WooCommerce order, a paid Blueky Lite payment or a FluentCommunity profile can send tickets. Off: any logged-in account |
| **Department required** | On | Customers must choose a department when they send a request |
| **Customers set priority** | On | Off: customers do not see the **Priority** field and new tickets are Medium. Staff can still change it on the ticket |
| **Auto-complete after** | 3 days | An answered ticket with no customer reply for this many days is completed. Enter 0 to never auto-close, up to 365 |

## The Attachments tab

| Option | Default | Note |
|:---|:---|:---|
| **File types** | jpg, jpeg, png, gif, webp, pdf | Comma separated. Supported: jpg, jpeg, png, gif, webp, heic, pdf, txt, log, zip, doc, docx, xls, xlsx, csv, mp4 |
| **Max size** | 5 MB | From 1 to 100. Your server still has its own limit per upload |
| **Files per message** | 5 | From 0 to 10. Enter 0 to turn attachments off |

JPG and PNG images are saved as WebP (quality 80%, longest side up to 2560 px), turned the right way up, and stripped of EXIF data such as GPS position. Files live in a protected folder that only people allowed to see the ticket can open; images show in the browser, other types download. Files stay with the ticket and are never deleted automatically.

## The Email privacy tab

| Option | Default | What it does |
|:---|:---|:---|
| **Hide email addresses** | Off | Email addresses and `mailto` links in pages, posts, widgets and comments are written as HTML characters. Bots reading the page source find no plain address, browsers show them normally and clicking still opens the mail app |
| **Only for visitors** | On | Logged-in people see addresses as written |

This does not touch REST, feeds, the admin or outgoing emails. If the site already uses the ASE plugin to hide emails, Blueky steps back and shows **ASE is handling this** with a **Turn off in ASE** link.

::: note Who counts as a customer
With **Only customers** on, someone who never bought anything and never joined the community sees "Support tickets are for customers" in the [support portal](ho-tro-khach-hang-cong-ho-tro).
:::

## Next steps

Route tickets to the right person in [departments and staff](ho-tro-khach-hang-phong-ban-nhan-vien), and decide which emails go out in [notification emails](ho-tro-khach-hang-email-thong-bao).
