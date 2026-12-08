---
title: Handle tickets: view, reply and assign
nav_title: Handle tickets
description: Open the ticket list, filter tickets that need a reply, answer customers, leave internal notes for your team and hand a ticket to someone else.
---

The **Tickets** page (Blueky → Customer support) is where staff read tickets, answer customers and pass tickets to colleagues. The steps below cover a normal ticket from start to finish.

## Before you start

- You must be an administrator or a staff member chosen in a [department](ho-tro-khach-hang-phong-ban-nhan-vien).
- The menu shows how many tickets wait for staff (new tickets and fresh customer replies).
- Staff who are not administrators use their own **Customer support** menu, which looks the same.

## Steps

::: steps
@step See what needs a reply
The **Needs reply** tab holds new tickets and fresh customer replies.

@step Narrow the list
Filter by department, staff or priority, or search a ticket number, subject or email.

@step Open and reply
Write your answer, attach files if needed, choose the next status in **Then set status**, then press **Send**.

@step Leave an internal note
Select **Internal note** to message your team. The customer never sees it and gets no email.

@step Hand it over
In the **Ticket** box on the right, change status, priority, department or staff, then press **Save changes**.
:::

::: tip
Press **View support portal** in the top bar to see the exact page customers use to send tickets. The **Settings** button next to it opens [Support settings](ho-tro-khach-hang-quy-tac-phieu).
:::

## The ticket list

Each tab shows a ticket count. Empty tabs are hidden to keep the row short, except **Open**, **Needs reply**, **All** and the tab you are on.

| Tab | Which tickets |
|:---|:---|
| **Open** | Every ticket that is not completed (the default view) |
| **Needs reply** | Tickets that are **Open** (new) and **Customer replied** |
| **In progress**, **Answered**, **On hold**, **Completed** | One tab per [status](ho-tro-khach-hang-trang-thai-uu-tien) |
| **All** | Every ticket |

Filters are **Department**, **Assignee** (with **Assigned to me**), **Priority** and a search box, **Search ticket #, subject, email**. The table columns are **Ticket**, **Subject**, **Department**, **Priority**, **Assigned to**, **Status**, **Last update**, 25 tickets per page. With no tickets the table says **No tickets yet**.

## The ticket screen

The main column shows the conversation in time order. Each message is labelled **Staff**, **Customer** or **Internal note**, with its attachments. At the bottom is the **Reply** form:

- A line under the reply box says which address the customer is emailed the reply at. It is hidden when you select **Internal note**.
- The attachment field appears only when **Files per message** is above 0.
- When you select **Internal note**, the **Send** button becomes **Add note**.
- Choosing **Completed** in the status list (and not sending a note) asks you to confirm, because the customer is emailed.
- If sending fails (for example a file is too big), what you typed is kept for 10 minutes.

The right column has three boxes:

| Box | What it holds |
|:---|:---|
| **Ticket** | **Status**, **Priority**, **Department**, **Assigned to** (pick **Assign automatically** to let the system choose), the **Save changes** button |
| **Customer** | Name, email, a **Profile** link, **Related product** (the order or payment the customer picked), **Other tickets** |
| **History** | Who did what and when (assignment, status change, note), the **Delete ticket** button (administrators only) |

::: caution Deleting a ticket is permanent
**Delete ticket** removes the ticket with all its messages and attachments and cannot be undone. The browser always asks again first.
:::

The first person to reply becomes the owner if the ticket had none. Changing the department without picking a person assigns it again inside the new department. The person assigned gets the **Assigned to you** email (unless you assign it to yourself), see [notification emails](ho-tro-khach-hang-email-thong-bao).

## Card on the Blueky Overview

The Blueky **Overview** page has a **Customer support** card. It shows **N need a reply** (or **All answered** when nothing is waiting), a line **N open tickets assigned to you**, and an **Open tickets** button that opens the **Needs reply** tab.

## Next steps

Learn every label in [statuses and priorities](ho-tro-khach-hang-trang-thai-uu-tien), or split the work automatically with [departments and staff](ho-tro-khach-hang-phong-ban-nhan-vien).
