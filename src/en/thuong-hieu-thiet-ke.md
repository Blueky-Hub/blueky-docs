---
title: Step 3: Logo, favicon and brand colors
nav_title: Logo and colors
description: Choose your logo and favicon, take the main color from the logo, set an accent color, check button colors in light and dark mode and apply them to Blocksy.
---

The **Design** step has one **Logo & colors** card with logo, favicon, main color, accent color and a preview. You only choose one main color; the rest (text, background, soft background, the dark version of buttons, link on dark) Blueky makes from it. The site font is fixed to Inter.

## How to use it

::: steps
@step Choose logo and favicon
Under **Logo** and **Favicon**, click **Choose** (or **Change**) to pick an image from the Media Library. Click **Remove** to drop it. Logo and favicon belong to WordPress, so changing them here changes them in the Customizer too.

@step Let Blueky take the main color
The first time, before any color is saved, Blueky takes the color from the logo (or favicon) and **Main color** says "from logo". To take it again later, click **Take colors from logo**: Blueky asks before replacing the palette.

@step Adjust the color if you want
Click the color swatch to pick another color, or edit the code. A short code like #FFF is turned into #FFFFFF when you save. If your brand has a second color, choose **My brand has an accent color** and pick it.

@step Check colors in light and dark mode
Read **Buttons in light and dark mode** and the check lines; set the dark color by hand if needed.

@step Read the "what will change" table and save
The **Saving will change these Blocksy palette colors** table lists the **Now** and **After saving** colors. Click **Save Brand Profile** to apply them, or **Undo** to drop the change you just made.
:::

## Colors in the profile

| Color (role) | How you get it |
|---|---|
| **Button (main color)** | You choose it, or it comes from the logo |
| **Button, dark version** | Made from the main color: same hue, lighter, so buttons stand out on a dark background. Also the button hover color in light mode |
| **Link on dark** | Made from the main color so it is readable on dark backgrounds |
| **Accent** | Made automatically, or your color when **My brand has an accent color** is chosen |
| **Text**, **Background**, **Soft background**, **Secondary** | Made from the main color |

Under **Buttons in light and dark mode**, each mode has contrast check lines: a button on dark needs 3:1 or more, white text on a button needs 4.5:1 or more, a link on dark needs 4.5:1 or more. Click the dark swatch or the link swatch to set it by hand; after that, changing the main color will not overwrite your dark color. **Make dark colors from the main color again** brings back the automatic color.

## Applying the colors to the theme

- **A site running Blocksy:** on save, colors are written to the Blocksy palette (the light one, and the dark one when the site has a dark mode), after a backup. The notice reads **Saved and applied to Blocksy.** Roles map to palette slots: main color slot 1, dark button slot 2, text slot 3, secondary slot 5, soft background slot 7, background slot 8, accent slot 9, link on dark slot 10.
- **Another theme:** colors and font are stored in the profile.

::: caution Saving changes the colors of the whole site
The "what will change" table shows each color slot before it changes. To go back before saving, use **Undo**; after saving, restore with the `blueky-site/blocksy-restore-options` ability. See [reading and writing the profile over MCP](thuong-hieu-mcp).
:::

Next: [step 4, website and contact](thuong-hieu-website-lien-he). Back to [what you sell, to whom](thuong-hieu-ban-gi-cho-ai).
