---
title: Multilingual docs setup
nav_title: Multilingual docs
description: Declare languages, create draft translations for one doc or the whole tree, name doc sets per language and switch multilingual on or off.
---

Docs has multilingual built in, with no Polylang or WPML needed. Each doc can have one version per language; the main language uses `/docs/doc-name/`. Other languages use `/docs/<code>/doc-name/`, or `/<code>/docs/doc-name/` when the site uses Blueky Languages and keeps the default **Before /docs**.

## How to use it

::: steps
@step Declare the languages
On the **Docs structure** screen, press **Docs settings…** and open the **Languages** section. In the **Language list** box, each line is one language: a code and a name, for example `en English`. The first line is the main language. Press **Save**; the notice **Languages saved.** appears.

@step Switch language tabs
The tree only shows docs of the selected language. The main language is marked **main**.

@step Create a translation
On a doc's row, choose **Translate into …** (creates a draft copy). For the whole tree, open the target language tab and press **Copy tree from …**.

@step Translate, then publish
Open each draft, translate the content and **Publish**.
:::

## Good to know

- A draft translation copies the title, URL, content, description, icon, sidebar title and the hide-contents switch; it is placed under the translation of the parent if there is one. Docs that already have a translation are left as they are.
- **Open the … version** jumps to the other language version of the same doc.
- A doc set can be named per language (the **Name in …** field); empty uses the original name.
- If the site has the Blueky Languages addon, the language list is managed in Settings › Languages, and the **Languages** section of Docs settings only has an **Open** button leading there; the **Multilingual** switch gives way to **Language address** (see [Docs appearance](trang-tai-lieu-giao-dien)).
- Turn off **Multilingual** in the **Appearance** section of Docs settings (sites without Blueky Languages): only the main language runs, and the tabs, the language switcher and the translations are hidden (from the tree, search and llms.txt). Translations and the list are kept, so turning it back on restores them. Translation URLs then redirect to the main version or show a 404. While it is off, the structure screen shows a reminder to turn it back on in Docs settings.
- With several languages, the top bar has a language picker and pages carry hreflang tags.

::: tip Written ahead in the GitHub repo
The same file name in `src/vi/` and `src/en/` is two translations of one doc; see [Set up GitHub sync](trang-tai-lieu-github-cai-dat).
:::

## Next steps

Adjust the shared look in [Docs appearance](trang-tai-lieu-giao-dien) or see the visitor's view in [What visitors see](trang-tai-lieu-doc-tren-web).
