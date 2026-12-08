---
title: Translate pages with AI into drafts
nav_title: Translate with AI
description: Connect AI, set the voice and model, then translate a page into a draft in parts; learn to continue after an error and to translate a draft again.
---

The **Translate with AI** button creates a translated draft of the page for you to read before it goes live. AI only runs when you press it and never publishes by itself.

## What you need

AI translation needs WordPress 7.0 or newer (it has the AI Client), AI not turned off on the site, and an AI provider running on the site (a provider plugin plus an API key, set up on the WordPress Connectors page). Connecting Claude from claude.ai so Claude can edit the site is the other direction; it does not give the site an AI to translate with.

The **AI translation** panel on the **Languages** page shows the state: **Ready** (with the provider name) or **Not connected**, plus the **Connect AI** and **AI settings** links. When it is not ready, the panel says why, for example a plugin is active but no API key is entered yet.

## The options

| Label | Where | What it does |
|---|---|---|
| **Voice and names to keep** | AI translation | Extra instructions for the AI (up to 4000 characters), for example "Warm, friendly tone. Keep the brand name as is." Filled from your Brand profile; edit it, then press **Save** |
| **AI model for translation** | Advanced | Pick a model from the list, or leave **Automatic (provider default)**. If AI is not connected yet, type a model id |

On top of your instructions the addon has a built-in translation standard: keep facts, names, numbers, prices and links; short sentences and common words; keep the paragraph, heading and list structure. This part cannot be edited in the interface.

## How to use it

::: steps
@step Check AI
On the **Languages** page, open **AI translation** and make sure it says **Ready**. If not, press **Connect AI**.

@step Set the voice
Edit **Voice and names to keep** if you need to, then press **Save**.

@step Press Translate with AI
Open the post in the main language and, in the **Language** box, press **Translate with AI** next to the language you need.

@step Wait and read it
The edit screen shows "Translating… part x/y" with a progress bar. When it finishes the page reloads; read the draft, edit it and publish.
:::

## What AI translates

The title, excerpt and content (blocks, HTML tags, shortcodes and links stay as they are), and the text of `alt`, `title`, `aria-label` and `placeholder`. AI also translates the SEO title, SEO description and social title and description (SEOPress, Yoast, Rank Math) and suggests a short slug in the target language. Internal links to posts that already have a published version in the target language switch to that version; otherwise they stay.

The work runs in the background in parts (about 3500 characters each), so the host does not cut it off midway. Leaving the page while it runs shows a warning.

A few limits keep it safe:

- Only people who may read the source post can translate it; private posts are not sent to AI.
- Users who are not administrators have a limit of 200 parts per day; administrators have none. When the limit is reached, try again tomorrow or ask an administrator.
- A translation that drops a shortcode, value or link of the original is rejected instead of saved, and secret fields (passwords, keys) are not copied.
- After 6 errors in a row the addon stops calling AI so it costs no more; press **Continue** to run again.
- A half-finished AI translation is cleaned up when the post is published.

## When AI hits an error

| You see | What to do |
|---|---|
| "AI could not finish: …" | Press **Continue from part %d** to run on from the failed part (finished parts are kept if the original has not changed), or **Retry AI** to start over |
| "Lost connection. Reload the page to continue." | Press **Reload** |
| "AI returned an unreadable answer. Try again." | Press **Retry AI** |
| "AI is not connected." | Follow the **AI translation** panel |

On a draft that has a source, **Translate again with AI** translates again from the original but overwrites the title, excerpt and content of the draft (it asks to confirm). A published version is never overwritten. Errors from the AI provider show in the provider's own wording after "AI could not finish:".

## Next steps

See how the draft sits in its translation group in [create and manage translations](da-ngon-ngu-ban-dich). On your first run, the [5-screen guide](da-ngon-ngu-bat-dau) translates the home page for you.
