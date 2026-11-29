---
title: Connect two Blueky sites with a code
nav_title: Connect two sites
description: Link a shop site with a blog using a connection code to place tour and product links in posts and to see the visits and orders each connection brings.
---

**Site connector** links two sites that both run Blueky with a connection code. A personal site or blog takes the tours, products, pages… of the shop site to place links and send visitors over; the shop site learns which visits and orders came from the blog. Customers still buy on the shop site as usual, and the two sites do not share a cart.

## The two roles in a connection

- **Shop site** (the source): shares content by creating a connection code.
- **Blog or personal site** (the receiver): pastes the code to pull the content in.

One site can hold both roles with different sites. Shared content is read-only: the other site only sees titles, links, images, short descriptions and prices of published content.

::: tip Requirements
Both sites run Blueky 0.1.28 or newer with a valid [License Key](cai-dat-he-thong-ma-ban-quyen). Without a key the **Connect** and **Create connection code** buttons are locked and the page shows a **License Key needed** box with an **Enter key** button. The other site must also use HTTPS.
:::

## How to use it

Open **Settings → Site connector**. The card sits in the **Website** group of the Settings page, and in the **Add-ons & modules** group of the left column.

::: steps
@step Shop site: create a code
In the **Share with a site** card, click what to share under **What to share** (for example Tours and Products; rarely used types sit under **Other types**). Click **Create connection code**, then copy the code. Pick at least one type.

@step Your blog: paste it
In the **Get content from a site** card, paste the code into the **Connection code** field (a code starts with `bkc1.`) and click **Connect**. A code works once and expires after 15 minutes; when it runs out click **Create a new code**.

@step Place the links
The shop site appears in the **Connected sites** table as **Active**. See "Place tours and products in posts" below.

@step Watch the numbers
The table on the shop site counts the visits and orders that came through each connection.
:::

## The Connected sites table

| Column | Content |
|---|---|
| **Site** | Name and address of the other site, with the direction of the connection. |
| **Content** | On the shop site: click to change the types you share, then **Save**; the other site gets the change at its next sync. On the blog: the types received and the item count. |
| **Numbers** | **visits** and **orders** (on the shop site). |
| **Status** | **Active**, with "Synced …" (blog) or "Read …" (shop site); **Error** with the reason. |
| Buttons | **Sync** (blog) pulls new content now; **Disconnect** removes the connection. |

The blog refreshes its content every hour and when you click **Sync**. Pages on the blog never call the shop site, so speed is not affected. Each content type pulls at most 300 items.

## Place tours and products in posts

- **Ecosystem products pattern:** right after connecting, the blog has a ready pattern "Ecosystem products · site name"; insert it from the Patterns tab of the editor.
- **Ecosystem products block:** type `/` and search the block name; in the sidebar choose the type, the number of items, grid or list, or pick exact tours.
- **Link inside a sentence:** select the words, click Link and type the tour name; tours of the shop site show up in the suggestions with the site name.
- **Love article:** the Product page box of a Love article in Content funnel has a group "From connected sites".
- **Shortcode** `[blueky_connected]` with the attributes `site`, `type`, `items`, `count` (1 to 24, default 3), `columns` (1 to 4, default 3), `layout` (`grid` or `list`), `image`, `excerpt`, `button`, `new_tab`.

Every link to the shop site ends with `?ref=`. The shop site records the visit (a 30-day cookie) and tags WooCommerce orders, bookings and payments made within 30 days.

::: caution Page cache
If the shop site uses page caching, let the cache skip links that carry `?ref=`, otherwise visits may not be counted.
:::

## Troubleshooting

| You see | What to do |
|---|---|
| "The connection code is wrong or has expired." | Create a new code on the shop site. |
| "This is not a Blueky connection code." | A code must start with `bkc1.`. |
| "This code belongs to this site. Paste it on the other site." | Paste it on the other site. |
| "The other site must use HTTPS." | Move the other site to HTTPS. |
| "The other site does not have Site connector yet. Update Blueky there." | Update Blueky over there, see [Updates](cai-dat-he-thong-cap-nhat). |
| "The other site has no active Blueky License Key." | Enter the License Key on the other site. |
| "The connection key cannot be read (WordPress salts changed)." | Disconnect, then connect again. |

## Disconnect

Click **Disconnect** on that site's row, on either site; the other site removes it too. Links already placed keep working but stop updating; to connect again you need a new code.

## MCP abilities

The module offers two abilities for AI: `blueky-site/list-connected-items` (list content taken from connected sites) and `blueky-site/sync-connected-sites` (sync now), see [Connect through MCP](cai-dat-he-thong-ket-noi-mcp).
