---
title: The Labs experiment list and its tabs
nav_title: Experiment list
description: The Blueky Labs screen lists every experiment under the In progress, Waiting to merge, Merged and Report tabs, with status and Edit, Off, On, Delete buttons.
---

The main Blueky Labs screen is a table with one experiment per row. You see at once which experiment is running, which is waiting to be merged and which is finished.

## The top bar

| Button | What it does |
|---|---|
| **New experiment** | Opens the form to create an experiment ([guide](blueky-labs-thu-nghiem-moi)) |
| **Developer** | Sets the name and the emails that receive merge notices; with no email, every other superadmin except the sender is notified ([details](blueky-labs-gop-vao-addon)) |
| **Requests** | Opens the [Requests](blueky-labs-yeu-cau) page, with the number of open requests |
| **Copy for LLM** | For the developer only: copies every unmerged experiment in the list to paste into an LLM |
| **Filter by addon** | Shown only when experiments belong to more than one addon: pick an addon, then press **Filter** |

## The tabs

- **In progress**: experiments you are trying, not yet sent to merge.
- **Waiting to merge (n)**: sent to merge, waiting for the developer. On this tab the tick box means **Merged**.
- **Merged (n)**: built into an addon. The first column is **Merged on**.
- **Report**: summary figures, see [Labs report](blueky-labs-bao-cao).

## Columns and labels

Each row has the experiment name (click to open the [detail page](blueky-labs-chi-tiet)), a sub-line **addon · code type · #number**, a **Status** cell, a **Latest change** column (description and time) and the buttons.

The status cell uses these labels:

| Label | Meaning |
|---|---|
| **On** / **Off** | The code is running or stopped |
| **Archived** | The experiment was archived; this row has no Off, On or Delete button |
| **Not sent** | Not sent to merge yet |
| **Waiting to merge** | Sent, the developer has not looked yet |
| **Seen** | The developer opened the experiment page |
| **Needs changes** | The developer sent it back with a reason; edit, then press **Send again** |
| **Merged** | Built into the addon, the experiment code is off |
| **Measuring ended** | The **Measure until** date has passed ([measure results](blueky-labs-do-ket-qua)) |

An experiment that turns itself off after a serious error shows **Turned off automatically after an error** with the error text on the detail page.

## The buttons on each row

- **Edit**: opens the code form in a pop-up.
- **Send to merge** or **Send again**: sends it to the developer. You can tick several rows and press **Send to merge (n)** in the bottom bar; before sending, the **Note for the developer** box appears.
- **Off** / **On**: stops or restarts the code. Turning on asks for confirmation because the code runs for everyone.
- **Delete**: the code stops at once; the snippet is deleted from FluentSnippets and the Labs history stays in the trash for 30 days.

With no experiments the screen shows **No experiments yet** and a **New experiment** button. Experiments whose target addon is "this site only" are not listed in Labs because there is nothing to merge.

Next: [open an experiment to preview and edit it](blueky-labs-chi-tiet).
