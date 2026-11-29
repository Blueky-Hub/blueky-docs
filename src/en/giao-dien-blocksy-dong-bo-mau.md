---
title: Sync colors and fonts with Blocksy
nav_title: Sync colors and fonts
description: The Brand profile writes colors and fonts into the Blocksy palette and typography, with a table of which slot holds which role in light and dark mode.
---

On a site that uses Blocksy, the colors and fonts of the Brand profile are the Blocksy palette and typography from the Customizer. The first time you open it, the profile shows exactly what Blocksy uses; when you click **Save Brand Profile**, the new values are written back into Blocksy.

## How it works

- **Read:** the profile takes colors from Blocksy's `colorPalette` and fonts from `rootTypography` and `h1Typography` to `h6Typography`. So colors and fonts have no separate copy in the profile.
- **Write:** only the color slots and fonts that differ from what is there get changed. Before writing, Blueky backs up the values it is about to change with the note "Brand Profile", then refreshes Blocksy's dynamic CSS.
- **A theme other than Blocksy:** colors and fonts stay in the Brand profile itself and are not written to the theme.

## Which slot holds which role

Blocksy calls the slots `palette-color-N`. In light mode the profile uses these:

| Role in the profile | Blocksy slot | Note |
|---|---|---|
| Main color (primary) | `palette-color-1` | Blocksy uses this slot for buttons |
| Dark version of the main color (primary_dark) | `palette-color-2` | Blocksy uses this slot for buttons on hover |
| Contrast, used for text (contrast) | `palette-color-3` | |
| Secondary color (secondary) | `palette-color-5` | |
| Secondary background (surface) | `palette-color-7` | |
| Main background (base) | `palette-color-8` | |
| Accent color (accent) | `palette-color-9` | |
| Link on dark (link_dark) | `palette-color-10` | |

When you build pages, use these slots through the `palette-color-N` slug or the CSS variable `var(--theme-palette-color-1)`, not fixed color codes.

## Dark mode

The dark palette (`darkColorPalette`) is written only when the site already has Blocksy's dark mode: either a dark palette exists, or the Color Mode Switch extension of Blocksy Pro is on. In dark mode the roles swap places so buttons still stand out:

| Role | Slot in the dark palette |
|---|---|
| Dark version of the main color | `palette-color-1` |
| Main color | `palette-color-2` |
| Accent color | `palette-color-9` |
| Link on dark | `palette-color-10` |

The dark background comes from slot 8 of the dark palette; if it is missing, `#212121` is used. Blocksy decides the other slots.

## Fonts

The site font is fixed to Inter, for both headings and body text. When the body font differs from the current value, Blueky updates `rootTypography`; if it was never saved, it is built with a 16px size and 1.65 line height. When the heading font differs, all six levels h1 to h6 change with it; a level that was never saved is built with sizes 40, 35, 30, 25, 20 and 16 px.

## Undo

If the new colors are not what you wanted, ask AI to restore the latest "Brand Profile" backup with the `blocksy-restore-options` ability (see [Backup and restore](giao-dien-blocksy-sao-luu)). To change another option besides colors and fonts, see [Site-wide options](giao-dien-blocksy-tuy-chon).
