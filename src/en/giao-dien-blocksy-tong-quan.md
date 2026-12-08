---
title: Blocksy theme overview
nav_title: Overview
description: Ask AI to change the header, footer, colors, fonts and CSS of a Blocksy site through Blueky, with automatic backups you can restore.
---

If your site runs the Blocksy theme, Blueky lets AI (through the MCP connection) read and change what you normally do in the Customizer: header, footer, colors, fonts, buttons and extra CSS. Every write is backed up first, so you can go back.

## What is in this group

These features have no screen of their own in the admin. They are five modules, and each one provides a set of MCP abilities (prefix `blueky-site/`) that AI calls. You turn each module on or off in the **Built-in modules** group of **Settings** › **Blueky Add-ons** (see [Install and set up](cai-dat)).

| Module | What it does | Guide |
|---|---|---|
| **Header Blocksy** | Edit the header layout and each element, transparent or sticky header | [Header](giao-dien-blocksy-header) |
| **Footer Blocksy** | Edit footer rows, columns and widgets | [Footer](giao-dien-blocksy-footer) |
| **Tuỳ chọn Blocksy** | Read and write fonts, colors, buttons and other site-wide options | [Site-wide options](giao-dien-blocksy-tuy-chon) |
| **Blocksy Customizer** | Look up the option catalog, edit Additional CSS, turn extensions on or off | [Catalog, CSS and extensions](giao-dien-blocksy-tuy-chinh) |
| **Blocksy dùng chung** | Backups, restore and CSS refresh for the four modules above (no abilities of its own) | [Backup and restore](giao-dien-blocksy-sao-luu) |

## Requirements

- The active theme must be Blocksy. If not, every ability returns "Active theme is not Blocksy." and changes nothing.
- The person acting needs the `edit_theme_options` capability (administrators have it). A few jobs need more, noted on each page.
- AI must be connected through MCP (see [Install and set up](cai-dat)).

## Colors and fonts from the Brand profile

On a Blocksy site the Brand profile keeps no color copy of its own: it reads the Blocksy palette and fonts directly, and writes back to Blocksy when you save. How the colors map to palette slots is explained in [Sync colors and fonts](giao-dien-blocksy-dong-bo-mau).

## Where to start

::: cards 2
- [Sync colors and fonts](giao-dien-blocksy-dong-bo-mau) {palette} — How the Brand profile writes into the Blocksy palette
- [Header](giao-dien-blocksy-header) {layout-dashboard} — Arrange logo, menu, buttons
- [Footer](giao-dien-blocksy-footer) {layers} — Columns, rows and widgets
- [Backup and restore](giao-dien-blocksy-sao-luu) {shield} — Go back to the version before AI edited
:::

To try it safely, start by asking AI only to read (get the current header or footer), then let it edit.
