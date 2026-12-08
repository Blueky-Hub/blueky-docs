---
title: Add AI provider keys in AI settings
nav_title: AI settings
description: Paste the API key of Anthropic, Google or OpenAI once in AI settings so every plugin shares it, check that the key works and keep it safe.
---

**AI settings** is where you paste the API key of an AI provider (Anthropic, Google, OpenAI…). The key is stored once and every plugin on the site shares it, so the AI features of Blueky work once a key is here.

## Before you start

::: note Requirement
This page is the **Connectors** screen of WordPress, so it only appears when your WordPress has that screen (WordPress 7.0 or newer). Blueky opens it inside the Blueky frame, in the **Advanced** item of the Settings column. It only shows when you turn on **Markdown for AI** in [Your profile](lam-quen-blueky-ho-so-cua-ban). Until a key exists, the **Add AI keys** job in the **Start here** box also leads here.
:::

You need an account and an API key from the provider you choose.

## How to use it

::: steps
@step Pick a provider
Each card is one AI service: Anthropic, Google, OpenAI…

@step Add the API key
Paste the key from that provider's account. It is stored once, and every plugin shares it.

@step Check the status
The button on each card shows whether the key works.
:::

::: caution Treat the key like a password
Never send it in chat or email. API keys stay out of the [settings export](cai-dat-he-thong-cong-cu): Blueky does not put them in the exported file.
:::

## AI settings versus the MCP connection

| | AI settings | AI connection (MCP) |
|---|---|---|
| What it does | Lets the site call an AI service to create content | Lets an AI assistant such as Claude work on the site |
| Needs | An API key from the provider | Two MCP plugins and a sign-in or Application Password |
| Read | This page | [Connect through MCP](cai-dat-he-thong-ket-noi-mcp) |

## Next steps

Once you have a key, finish the [site info](cai-dat-he-thong-thong-tin-trang-web) and the brand profile so AI writes in your voice.
