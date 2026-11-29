---
title: Create a new experiment in Blueky Labs
nav_title: Create an experiment
description: "Create a CSS, JS, PHP or HTML experiment: pick the code type and addon, paste the code, write a one-line description and press Save and turn on to run it live."
---

An experiment is a piece of code that runs on the live site together with a one-line description. You create it right inside Labs, in a pop-up, without opening FluentSnippets.

## How to use it

::: steps
@step Open the form
Go to **Blueky Labs** (the button at the bottom of the sidebar) and press **New experiment**.

@step Pick the code type and addon
Choose a **Code type** (CSS, JS, PHP or HTML). Leave **Addon** on **Detect from code** if you are not sure: Labs guesses the addon from markers in the code, or uses the addon you chose last time.

@step Write what changed
Fill in **What changed** with one line: what you change and why. This box is required on every save.

@step Paste the code
Paste the code in the **Code** box. No `<style>`, `<script>` or `<?php` tag is needed.

@step Choose where it runs (if needed)
On the **Runs on** row keep **Auto** or choose **Head**, **Body** or **Footer**, together with **Visitor pages** and/or **Admin**.

@step Save and turn on
Press **Save and turn on**. The code runs on the live site right away.
:::

## The fields in the form

| Field | Used for |
|---|---|
| **Code type** | CSS, JS, PHP or HTML. Chosen when you create it and not changeable afterwards |
| **Addon** | The addon that receives the code if the experiment works. **Detect from code** lets Labs guess |
| **What changed** | One line, "what and why". Also written to the snippet description in FluentSnippets |
| **Code** | What runs. The box has syntax colouring |
| **Runs on** | **Auto** (CSS and HTML in the head, JS in the footer), **Head**, **Body**, **Footer**; plus **Visitor pages**, **Admin**. PHP always runs everywhere, so this row is hidden |
| **More options › Name** | If empty, the name is taken from the first description |
| **More options › Original instruction** | The instruction you gave Claude, word for word |
| **More options › Needs experiments** | Numbers of other experiments that must run with this one, comma separated |

## Hints for each code type

- **CSS** runs on visitor pages, in the page head. No `<style>` tag.
- **JS** runs on visitor pages, at the end of the page. No `<script>` tag.
- **PHP** runs everywhere and is checked for syntax errors before saving. Do not write `<?php`.
- **HTML** is printed in the page head.

::: caution Code runs live as soon as it is saved
An experiment that is **On** runs for every visitor of the site as soon as you save. Try it first on a page few people see, and remember how to stop it: the **Off** button on the experiment row in the [list](blueky-labs-danh-sach).
:::

Detailed conditions and priority live in FluentSnippets: the form has a **Conditions, priority: open in FluentSnippets** link. Keep each experiment to one change; if it touches two addons, make two experiments.

After saving, continue with [Preview, edit and roll back](blueky-labs-chi-tiet), or ask Claude to write the code with the [sample instructions](blueky-labs-claude).
