---
title: Ticket statuses and priorities explained
nav_title: Statuses and priorities
description: What the 6 statuses and 4 priorities mean, the labels staff and customers see, and the moments a ticket changes status on its own.
---

Every ticket has a status and a priority. Staff and customers see slightly different labels, and a few status changes happen on their own.

## Statuses

| Staff see | Customers see | When |
|:---|:---|:---|
| **Open** | **Awaiting reply** | The customer just sent the ticket |
| **In progress** | **In progress** | Staff choose it when replying or in the **Ticket** box |
| **Answered** | **Answered** | The default after staff send a reply |
| **Customer replied** | **Awaiting reply** | The customer added a reply |
| **On hold** | **On hold** | Staff choose it when they must wait |
| **Completed** | **Completed** | Staff close it, the customer closes it, or it completes by itself |

In the ticket tabs, **Needs reply** holds the two statuses that wait for staff: **Open** and **Customer replied**. In the customer portal, the tab for **Answered** tickets is called **Replied**.

## Priorities

**Low**, **Medium**, **High**, **Urgent**. Customers pick one when they send a request (default **Medium**), and staff can change it in the **Ticket** box.

## When a ticket changes status by itself

- The customer replies: the ticket becomes **Customer replied**. If it was **Completed**, it reopens and the **History** records it.
- Staff reply: the ticket takes the status you picked in **Then set status** (default **Answered**).
- The customer presses **Close request** in the portal: the ticket becomes **Completed** and staff get an email.
- Auto-complete: an **Answered** ticket with no customer reply after the number of days set in **Auto-complete after** (default 3) is closed, and the history reads "Closed automatically: no reply from the customer in N days". This check runs every hour.

::: note Closed by mistake
The customer only has to reply on the ticket page to reopen it, and the whole earlier conversation is kept. The auto-close email also has a **Reopen ticket** button.
:::

## Next steps

Set the auto-complete days in [ticket rules](ho-tro-khach-hang-quy-tac-phieu), or see how to change the status while replying in [handle tickets](ho-tro-khach-hang-xu-ly-phieu).
