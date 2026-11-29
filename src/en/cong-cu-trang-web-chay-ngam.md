---
title: What Blueky does in the background to keep the site fast
nav_title: Background tasks
description: Blueky clears the page cache when the design changes, slims post lists, loads its screens faster and moves addons to new folder names on its own.
---

Blueky does the four jobs below on its own, with no settings screen. Read on to know when they happen and how to adjust them if needed.

## Clearing the page cache automatically

Cache plugins clear a post when you save it, but they do not know when Blueky changes the header, footer, colors, fonts or menu, so visitors could see the old design until the cache expires (LiteSpeed defaults to 7 days). So Blueky clears the whole page cache when something shared by every page changes:

- the theme customization, additional CSS, menus and widgets;
- the site title, tagline and site icon;
- changes Blueky writes through the admin or the AI connection (MCP), and when an addon reports a change shown on every page.

It supports LiteSpeed Cache, WP Rocket, W3 Total Cache, WP Super Cache and WP Fastest Cache. Several changes in one request clear the cache once, at the end. It runs only when someone who can edit the design makes the change (or WP-Cron or WP-CLI does); a plugin writing options on the public site does not keep clearing the cache.

## Slim lists for Content funnel and Docs

The post lists of **Content funnel** and **Docs** show only Title, **Status**, the taxonomy (such as Funnel or Docs set), Author and Date by default. Columns added by other plugins (SEO, for example) are hidden, not removed; bring them back in **Screen Options** at the top. If you have chosen your own columns, Blueky keeps them. Status becomes a label (Draft, Published, Pending…) instead of the "— Draft" stuck after the title. Filters, search and bulk actions stay WordPress's own.

## A fast lane for Blueky screens and the community API

Blueky installs a small file in `mu-plugins` (the "fast lane") so a few requests do not load every plugin:

- **Switching screens inside Blueky without a page reload**: only Blueky, its addons, the plugins they need and security or login plugins are loaded.
- **The community API** (FluentCommunity and Blueky Community): a few heavy plugins that take no part there are skipped (MCP connection, Site Kit, SEOPress, Blocksy Companion).

Every other request loads all plugins as usual, and WordPress still checks permissions. Whoever manages the hosting can tune it with constants in `wp-config.php`: `BLUEKY_FAST_LANE_KEEP` (keep extra plugins), `BLUEKY_FAST_LANE_SKIP` (skip extra ones in the community lane), `BLUEKY_FAST_LANE_COMMUNITY` set to `false` (turn the community lane off), `BLUEKY_FAST_LANE` set to `false` (turn both off). **Blueky Labs** does not use the fast lane.

## Moving addons to a new folder name

Some addons once changed folder names (for example Gateway to Lite, tour booking to Booking, bluekykit-docs to Docs). When an administrator who may install plugins opens the admin, Blueky downloads the new package (with your License Key), installs it, activates it and removes the old folder. Tours, orders, bookings, docs and settings stay as they are. For the main plugin you then see "Blueky Master moved back to its usual folder (blueky). Your License Key, add-ons, content and settings are unchanged." If something fails, Blueky tries again after 6 hours.

## Next steps

The protection jobs are in [Superadmin protection for the Blueky plugin](cong-cu-trang-web-bao-ve-superadmin). To tidy the admin too, see [Safe defaults and a quieter admin](cong-cu-trang-web-an-toan-quan-tri).
