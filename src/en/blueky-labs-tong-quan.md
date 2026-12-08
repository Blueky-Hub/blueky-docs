---
title: "Blueky Labs: try ideas on your live site"
nav_title: Overview
description: Blueky Labs lets you try a CSS, JS or PHP change on your live site, measure it, go back to an older version and send what works to be merged into an addon.
---

Blueky Labs is the place to try an idea on a running site without editing the theme or a plugin. You paste the code, write one line saying what you change and why, press **Save and turn on**, then look and measure. If it does not work, turn it off or delete it; if it does, send it to the developer to build into the addon.

## Who Labs is for

Labs is for marketers and Blueky superadmins. The **Blueky Labs** button sits at the bottom of the sidebar, next to your avatar, with the number of running experiments. Other users do not see it.

::: note Labs runs code with FluentSnippets
A new experiment is saved as a FluentSnippets snippet and runs through that plugin. A site without FluentSnippets shows **FluentSnippets is not active** with an **Install FluentSnippets** link. Install and activate it before you create an experiment.
:::

## The three tabs of Labs

The top of Labs has three tabs: **Experiments**, **Requests** and **Settings** (the developer, the Copy for LLM button, the main site that collects requests). The **New experiment** and **New request** buttons sit side by side at the top of the page.

## The four steps of an experiment

::: steps
@step Try an idea
Press **New experiment** (the button at the top of Labs), paste the code (or ask Claude to write it) and write a one-line description. Press **Save and turn on**: the code runs on the live site right away. See [Create a new experiment](blueky-labs-thu-nghiem-moi).

@step Look and measure
Open the page on a computer and a phone. To change something press **Edit**: every save is kept and you can go back to any version. See [Preview, edit and roll back](blueky-labs-chi-tiet) and [Measure results](blueky-labs-do-ket-qua).

@step Did not work? Drop it
Press **Off** to stop it for now, or **Delete** to drop it for good. Deleting sends nothing to the developer.

@step Worked? Send to merge
Press **Send to merge**. The developer gets an email and builds the code into the addon; when the addon updates, the experiment turns off by itself and moves to the **Merged** view. See [Send an experiment to be merged](blueky-labs-gop-vao-addon).
:::

## In this group

::: cards 2
- [Create a new experiment](blueky-labs-thu-nghiem-moi) {lightbulb} — code type, where it runs, description
- [The list and its views](blueky-labs-danh-sach) {list-checks} — In progress, Waiting to merge, Merged, Hidden
- [Preview, edit, roll back](blueky-labs-chi-tiet) {eye} — the detail page and history
- [Measure results](blueky-labs-do-ket-qua) {chart-column} — control group, main event
- [Send to merge](blueky-labs-gop-vao-addon) {git-branch} — developer, Needs changes, Copy for LLM
- [Requests and notes](blueky-labs-yeu-cau) {flag} — ask the developer for work
- [Report](blueky-labs-bao-cao) {trending-up} — speed and measurements
- [Use Claude with Labs](blueky-labs-claude) {bot} — sample instructions and MCP
:::

::: tip Site broken after turning on an experiment?
Press **Off** on the newest experiment. To see a page with no experiment at all, add `?bk_labs_off=1` to the end of its address (this only applies to older experiments that Labs runs itself).
:::

Start with [Create a new experiment](blueky-labs-thu-nghiem-moi).
