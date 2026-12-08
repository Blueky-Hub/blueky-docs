---
title: Send an experiment to be merged into an addon
nav_title: Merge into an addon
description: "When an experiment works, press Send to merge so the developer builds it in; track Waiting to merge, Needs changes and Merged, and use Copy for LLM."
---

Experiment code is only a temporary home. When it works, you send it to the **developer** to build into the right addon, so the feature stays in the plugin even after you drop the experiment.

## How to use it

::: steps
@step Set the developer (once)
Open the **Settings** tab of Labs, **Developer** section: fill in the **Name** (shown on the Send button) and the **Notify emails** (separate several with commas), then press **Save**. With no email, every other superadmin except the sender is notified.

@step Keep the experiment On and press Send to merge
Press **Send to merge** on its row, or tick several rows and press **Send to merge (n)** in the bottom bar.

@step Fill in the note box
Tick at least one place under **Tested on (required)**: **desktop**, **phone**, **visitor (logged out)**, **member**. Add a **Note for the developer** if needed and press **Send**.

@step Follow it
The experiment moves to the **Waiting to merge** view. When the developer opens the page the label becomes **Seen**.
:::

## The hand-over states

| Label | Meaning | What you do |
|---|---|---|
| **Not sent** | Not sent to merge yet | Press **Send to merge** when it is done |
| **Waiting to merge** | Sent, waiting for the developer | Wait; if you change more, press **Send again** so the developer has the new version |
| **Seen** | The developer opened it | Wait |
| **Needs changes** | The developer sent it back with a one-line reason | Edit, then press **Send again** |
| **Merged** | The code is in the addon, the experiment code is off | Nothing |

Every send, send-back and merge triggers an email (many experiments at once are grouped into one). The subject starts with **[Blueky Labs]**.

## For the developer

- Open the experiment detail page: Labs records **Seen** and shows a **Needs changes** button. Enter **What needs to change (one line)** and press **Send back**; the sender gets an email with the reason.
- **Copy for LLM** (in the list toolbar, when turned on in the **Settings** tab → **Copy for LLM**, or on each experiment) copies the code, changes, notes, measurements and the spots to fix as text to paste into an LLM that merges it into the addon. **Full** adds every version's diff and instruction.
- When the addon is updated to a version that contains the code, the site marks the experiment **Merged** by itself, turns the experiment code off and tells the sender.
- If the update did not mark it: in the **Waiting to merge** view tick the rows and press **Merged (n)**, or on the detail page press **Merged**, enter the addon and version, then **Turn off and mark merged**.

::: note Experiments for this site only
An experiment whose target addon is "this site only" is not merged into a plugin and is not listed in Labs. An experiment that is already merged cannot be sent again.
:::

Before sending, open the **Before merging** box on the [detail page](blueky-labs-chi-tiet) and fix the spots the reader flagged. To ask the developer for something that is not an experiment, use [Requests](blueky-labs-yeu-cau).
