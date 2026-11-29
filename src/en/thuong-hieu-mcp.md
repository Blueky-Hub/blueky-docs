---
title: Read and write the brand profile over MCP
nav_title: Read and write via MCP
description: Two Blueky MCP abilities let Claude read and update the brand profile: parameters, required permissions, what can change and cautions when writing colors.
---

When the site is connected to Claude over MCP, Claude reads and edits the Brand Profile with two abilities in the `blueky-site` group. This helps when you have no AI key for the **Fill with AI** button, or when you want to set items that have no field on screen yet, such as [voice](thuong-hieu-giong-van).

## The two abilities

| Ability | Permission needed | What it does |
|---|---|---|
| `blueky-site/get-brand-profile` | Edit posts (`edit_posts`) | Reads the profile |
| `blueky-site/update-brand-profile` | Administrator (`manage_options`) | Writes the profile; only the fields sent change |

The descriptions of both abilities are in English only because they are written for AI.

## Reading the profile

`get-brand-profile` returns name, slogan, description, intro, role models, voice, colors by role with the matching Blocksy palette slot, fonts, contact, the creator, co-creators, the content profile, featured products, logo and progress. The progress part (`readiness`) and the AI status are always included so Claude knows what is still missing.

| Parameter | Meaning |
|---|---|
| `part` | Only some parts: `brand`, `creator`, `product`, `voice`, `look`, `website`, `contact`, `readiness` (default all) |
| `raw` | Also return values as stored |
| `with_fields` | Also return the type, label and hint of every field, the products you can pick from, the tones and the AI models |
| `lang` | A language code (for example `en`) to get that language's profile; empty means the main language |

## Writing the profile

`update-brand-profile` takes the groups below; only fields that are present change.

| Group | Includes |
|---|---|
| Brand | `name`, `slogan` (also the WordPress Site Title and Tagline), `description`, `intro`, `models` |
| Voice | `voice`, `tone`, `words_use`, `words_avoid` |
| Content | `content`: product name, status (`selling` or `waitlist`), what buyers get, customer, not for, pain, difference, stories, proper names, written-first language, how to address readers, spoken style (`some` or `limited`), sales page, waitlist page, counted in, Truth vault, method page, FAQ page |
| Colors, fonts, contact | `colors`, `fonts`, `contact` (email, phone, address) |
| People | `creator` (account ID), `creator_profile`, `team` |
| Featured products | `featured`: a list of product IDs, up to 12 |
| Language | `lang`: the language of the profile being written |

The sales page, waitlist page, Truth vault, method page and FAQ page are links: a full URL or a path starting with "/".

## Good to know when writing

- The ability is marked as one that can overwrite data, so your app may ask you to confirm before it runs.
- `colors` takes colors by role; if you send only `primary`, the dark button color and the link on dark are derived. The font is always saved as Inter.
- On a Blocksy site, colors are written to the Blocksy palette after a backup; undo with the `blueky-site/blocksy-restore-options` ability.
- `team` replaces the whole list (up to 10 people); `[]` clears it.
- Only write what the site owner said; never invent stories or numbers.

```prompt Copy the prompt
Read this site's Brand Profile. For the sections that are still empty, ask me instead of guessing. Then update the site name, slogan and description from the text I paste below, and set the tone to Friendly.
```

After writing, reopen the page to check the result in the [steps of the profile](thuong-hieu-tong-quan), or see [Fill with AI](thuong-hieu-dien-nhanh-ai) if you would rather do it on screen.
