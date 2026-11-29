---
title: Manage support tickets with an AI assistant over MCP
nav_title: AI assistant via MCP
description: Five MCP abilities let an AI assistant read support settings, list and read tickets, draft replies, leave internal notes and update tickets.
---

When the site is connected to an AI assistant over MCP (the Blueky AI connection), the Blueky Support addon registers five more abilities so the assistant can read and handle tickets for you. How to connect is on the [Setup](cai-dat) page.

## The five abilities

| Ability name | What it does | Who can use it |
|:---|:---|:---|
| **Get Support Settings** | Reads the support setup: departments and staff, the default administrator, who can open tickets, auto-complete days, attachment rules, which emails are on, the support portal address | Administrators |
| **List Support Tickets** | Lists tickets, most recently updated first | Support staff |
| **Get Support Ticket** | Reads one ticket by ID or ticket number, with every message, attachment names and the history | Support staff |
| **Reply to Support Ticket** | Adds a reply as the connected user | Support staff |
| **Update Support Ticket** | Changes status, priority, department or assignee | Support staff |

Ability names and descriptions are written in English so the AI model understands them, with no Vietnamese version.

## Common parameters

- **List Support Tickets** filters by `status`, `waiting` (tickets that need a staff reply: Open and Customer replied), `active` (every ticket that is not completed), `department`, `priority`, `assignee`, `customer`, `search` (ticket number, email or words in the subject), `page` and `per_page` (up to 100).
- **Reply to Support Ticket** takes `message` (required), `internal` and `status`. With `internal` false the customer sees the reply and gets an email; the ticket becomes **Answered** unless you choose `in_progress`, `on_hold` or `closed`. With `internal` true it is only an internal note and no email goes out.
- **Update Support Ticket** takes `status`, `priority`, `department` and `assignee` (a user ID; 0 means assign automatically by department). When you change `department` without naming `assignee`, the ticket is assigned again inside the new department.

::: caution Approve before sending
The ability description tells the assistant to draft the reply for the site owner to approve before sending, unless told to send. A sent reply reaches a real customer by email, so review it.
:::

When a ticket cannot be found the ability returns the error "Ticket not found".

## Next steps

Understand the status values in [statuses and priorities](ho-tro-khach-hang-trang-thai-uu-tien), or do the same things by hand in [handle tickets](ho-tro-khach-hang-xu-ly-phieu).
