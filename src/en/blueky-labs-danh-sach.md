---
title: The Labs experiment list and its views
nav_title: Experiment list
description: The Blueky Labs screen lists every experiment; pick the In progress, Waiting to merge, Merged, Hidden, Report or Trash view, with status and row buttons.
---

The **Experiments** screen of Blueky Labs is a table with one experiment per row. You see at once which experiment is running, which is waiting to be merged and which is finished.

## The page header and toolbar

The top of Labs has three tabs: **Experiments**, **Requests** (with the number of open requests) and **Settings**. Two buttons side by side, **New experiment** and **New request**, open their form directly in a popup.

| Item | What it does |
|---|---|
| **New experiment** | Opens the form to create an experiment ([guide](blueky-labs-thu-nghiem-moi)) |
| **New request** | Opens the form to send a request ([guide](blueky-labs-yeu-cau)) |
| **Requests** tab | Opens the [Requests](blueky-labs-yeu-cau) page |
| **Settings** tab | Sets the developer, the Copy for LLM button and the main site that collects requests ([details](blueky-labs-gop-vao-addon)) |
| **Filter by addon** | Shown only when experiments belong to more than one addon: pick an addon, then press **Filter** |
| **View** | A select with the ways to view the list, see below |
| **Copy for LLM** | For the developer only, and only shown when turned on in the **Settings** tab: copies every unmerged experiment in the list to paste into an LLM |

## The ways to view the list

The **View** select replaces the old row of tabs:

- **In progress**: experiments you are trying, not yet sent to merge.
- **Waiting to merge (n)**: sent to merge, waiting for the developer. Here the tick box means **Merged**.
- **Merged (n)**: built into an addon. The first column is **Merged on**.
- **Hidden (n)**: only shown when some experiments are hidden.
- **Report**: summary figures, see [Labs report](blueky-labs-bao-cao).
- **Trash (n)**: deleted experiments, which you can restore within 30 days.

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
- **Hide**: removes the experiment from the list (for example code that is not an experiment, from another plugin). The code keeps running as usual; find it again in the **Hidden** view.
- **Delete**: the code stops at once; the snippet is deleted from FluentSnippets and the Labs history stays in the trash for 30 days, and you can restore it from the **Trash** view.

With no experiments the screen shows **No experiments yet** and a **New experiment** button. Experiments whose target addon is "this site only" are not listed in Labs because there is nothing to merge.

Next: [open an experiment to preview and edit it](blueky-labs-chi-tiet).
