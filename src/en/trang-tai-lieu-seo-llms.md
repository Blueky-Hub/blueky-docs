---
title: SEO and llms.txt for the docs site
nav_title: SEO and llms.txt
description: Docs adds meta descriptions, schema, a sitemap and llms.txt Markdown files so Google and AI read your docs more easily with no setup.
---

Docs pages come with parts that help search engines and AI understand the content, with nothing extra to install. You only need to write a good title and description for each doc.

## SEO for each doc

Docs adjusts the title, description, content type and sitemap directly inside SEOPress, and still runs when there is no SEO plugin. When the site uses Yoast SEO, Rank Math, The SEO Framework or All in One SEO, that plugin prints the description tag itself and Docs adds none, to avoid duplicates.

| Part | How it works |
|---|---|
| Description | Uses the **Meta description** field; empty falls back to **Description (under the title)**, then the excerpt, then the start of the content, cut at about 160 characters. A password-protected doc does not leak its description |
| `/docs/` index title | “Docs – site name” |
| Content type | Each doc is declared as an article (`og:type` article) |
| Schema | TechArticle, BreadcrumbList, FAQPage (from collapsible Q and A blocks) and WebPage for the index |
| Sitemap | Docs join the SEOPress sitemap; grouping pages (empty body) are left out |
| Doc set pages | Marked `noindex` to avoid duplicating the set's first page |
| No SEO plugin | Docs still prints the description tag and sets the index title |

Fill in **SEO title** and **Meta description** in quick edit (see [Write a doc](trang-tai-lieu-soan-bai)). These two fields only show when an SEO plugin is active.

## llms.txt for AI

Docs creates three kinds of address automatically, covering only published docs without a password:

| Address | Content |
|---|---|
| `/llms.txt` | An index: doc sets by language, one line per doc with a Markdown link and description |
| `/llms-full.txt` | The full text of every doc in one Markdown file |
| `/docs/doc-name.md` (and `/docs/<code>/doc-name.md`) | The Markdown version of each doc; its canonical points to the original HTML page so search engines do not treat it as a duplicate |

The result is kept until a doc changes, for one day at most. `llms-full.txt` can be several MB, so it is stored as a file in the uploads folder; while it is being rebuilt, other requests get a 503 and can retry a few minutes later. If the site root already has a real `llms.txt` file, that file wins. With multilingual off, translations are left out of these files.

::: tip Get a doc into an AI chat fast
The **Copy page** button on each doc copies it as Markdown, handy to paste into an AI conversation.
:::

## Next steps

To let AI write and edit docs for you, see [Docs MCP abilities](trang-tai-lieu-mcp). See the visitor's view in [What visitors see](trang-tai-lieu-doc-tren-web).
