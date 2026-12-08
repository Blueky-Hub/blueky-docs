---
title: Fill the brand profile with AI from text or links
nav_title: Fill with AI
description: Paste text, a link to your About page or scan the site so AI drafts the Brand Profile. You review every field, then click Save; AI never saves for you.
---

**Fill with AI** reads the source you give it (pasted text, links, or this site itself) and drafts the profile fields. The result only lands in the form: you review it, rewrite it in your own words, then click **Save Brand Profile**; the AI never writes straight into the profile. It only copies facts found in the source; fields with no data stay empty.

## Before you start: advanced mode and an AI API key

AI is an advanced tool: the **Fill with AI** button in the guide box and the **AI settings** entry only show when you turn on **Advanced mode** (**Markdown and AI**). How to turn it on is in [Write in Markdown](noi-dung-markdown).

This button uses the WordPress AI Client, so you need an API key in **AI settings** (Anthropic, Google or OpenAI); every plugin on the site shares it. Without a key the box shows **Add an AI key first** with the **Open AI settings** and **Later** buttons. No key is fine too: connect Claude to the site over [MCP](thuong-hieu-mcp) and ask Claude to fill the profile.

## How to use it

::: steps
@step Open the box
In the **Quick guide** box on the right, or in the guide dialog when you open the profile, click **Fill with AI**.

@step Choose the scope
Under **Fill**, choose **This step** or **All 4 steps**. All 4 steps calls the AI once for every field, which saves quota.

@step Give a source
Paste content into **Paste text** (company profile, About page, product notes, a filled-in [profile template](thuong-hieu-mau-nhap-xuat)) and/or links into the link box (one per line, up to 3). Choose **Also scan this site (pages, posts, footer)** if you want the AI to read the site. Leave both empty and the AI scans the site.

@step Decide about existing text
Choose **Replace fields that already have text** if you want to overwrite filled fields. Without it only empty fields are filled.

@step Read & fill, then review
Click **Read & fill**. When done, the page says "AI filled … fields from …". Check each field, edit it, then **Save Brand Profile**.
:::

## Which fields the AI fills

| Step | Fields the AI fills |
|---|---|
| Who you are | Brand name, slogan, site description, quick intro, About page, and the creator (name, role, introduction, credentials, links, personal About page) |
| What you sell, to whom | Product name, status, what buyers get, target customer, not for, customer pain, what makes you different, true stories, sales page |
| Website & contact | Guides, email, phone, address |

The Design step (logo, colors) is not filled by AI.

## If the AI reports an error

| Message | What to do |
|---|---|
| **Your AI key is out of quota** | Free keys have small limits: wait, turn on billing for the key, or add another provider key in AI settings |
| **The AI key was refused** | Check the key in AI settings |
| **The AI service is busy right now** | Try again in a minute |
| **The AI took too long to answer** | Fill one step at a time, or untick "Also scan this site" |
| **The AI answer could not be read** | Try again, or fill one step at a time |
| **Too many AI requests in the last hour. Try again later.** | Each person has a limit of 60 AI calls per hour; wait and try again, or fill all 4 steps in one go |
| **The link answered …** or **The page has almost no readable text** | Facebook, LinkedIn and pages behind a login block reading: copy the text and paste it instead |

::: caution This is a first draft
Read it and rewrite it in your own words before using it. A filled-in template keeps the order right (for example tour stops) better than free text.
:::

For a template to fill in first, see [the profile template and export, import](thuong-hieu-mau-nhap-xuat). Review the fields just filled in [step 1](thuong-hieu-ban-la-ai).
