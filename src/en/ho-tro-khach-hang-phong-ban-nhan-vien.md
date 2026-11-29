---
title: Departments and support staff: automatic routing
nav_title: Departments and staff
description: Create departments, pick staff for each one and see how a new ticket goes to the person with the fewest open tickets in its department.
---

The **Departments** tab in Support settings decides who gets a new ticket. You create departments, pick staff for each, and a new ticket goes to the person with the fewest open tickets.

## Before you start

Open Blueky → Settings → **Support settings**, tab **Departments**. When the addon is first activated, two departments are created for you: **Technical support** and **Sales & billing**. You can edit or delete them.

Only people with the administrator, shop manager or editor role can be picked as support staff. Someone who loses the role or is deleted from the site is removed from the departments automatically.

## Steps

::: steps
@step Add departments
Type a name in the **+ New department** row, plus a short note for customers.

@step Pick the staff
Tick staff names for each department. A new ticket goes to whoever has the fewest open tickets.

@step Save once
One **Save** button at the bottom keeps the changes from every tab.
:::

## Columns of the department table

| Column | Use |
|:---|:---|
| **Name** | The department name, shown in the lists customers and staff choose from |
| **Shown to customers** | One short line, for example opening hours |
| **Staff** | The people who receive this department's tickets |
| **Shared email** | Optional. Also gets a copy of every new ticket of this department, for example a team inbox |
| **Delete** | Tick it and **Save** to delete the department. Old tickets are kept |

The blank row at the bottom adds a new department. A row without a name is ignored when you save.

## How a new ticket is assigned

1. The system looks at the staff of the department the ticket picked.
2. The person with the fewest unfinished tickets gets it; on a tie it rotates, starting after the person assigned last time.
3. A department with no staff, or a ticket without a department: it goes to the **Default administrator** (set in the **Tickets** tab, otherwise the first administrator).

::: tip Want to choose the person yourself
On the ticket screen, pick someone in **Assigned to**. Pick **Assign automatically** to let the system route it again.
:::

## Next steps

Set the default administrator and other rules in [ticket rules](ho-tro-khach-hang-quy-tac-phieu), then see how staff work a ticket in [handle tickets](ho-tro-khach-hang-xu-ly-phieu).
