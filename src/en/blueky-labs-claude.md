---
title: Use Claude with Blueky Labs
nav_title: Use Claude with Labs
description: Use the sample instructions in Labs to ask Claude to write, change and turn off experiments, and see the MCP abilities Claude uses to work with Labs.
---

You do not have to write the code yourself: ask Claude to make the experiment, then you look and measure. Labs has ready-made instructions and a set of MCP abilities so Claude can read, create and change experiments.

## How to use it

::: steps
@step Open the guide
On the Labs screen press **Guide** (the Blueky guide panel). At the bottom of the panel is the article **Sample instructions for Claude**.

@step Copy a template
Press **Copy** next to the right template and fill in the `[brackets]` (what to change, which page, the experiment name).

@step Send it to Claude
Paste it into Claude that is [connected to your site](cai-dat). Claude creates the experiment, and you check the result on the [detail page](blueky-labs-chi-tiet).
:::

## The ready-made templates

| Template | Use it when |
|---|---|
| **Look (CSS)** | You change how an element looks: button size, colour, layout on phones |
| **Behaviour (JS)** | You want the page to do something when a visitor clicks, scrolls or opens. The template already tells Claude to add measuring calls |
| **Feature (PHP)** | You change what happens on the server, for example hiding the admin bar for one group |
| **Change an experiment** | You change one line of an existing experiment and keep the rest |
| **Turn off or on** | You stop or restart an experiment without deleting it |
| **Site broke** | You turn off the experiment that caused an error and send back the error picture |

Tips for writing the instruction: call an experiment by the same name every time, give the page link and CSS class when you know them, and keep to one change per experiment.

## The Labs MCP abilities

Claude works with Labs through these abilities (the full names start with `blueky-site/`):

| Ability | What it does |
|---|---|
| `list-labs` | Lists experiments with status, version and figures |
| `get-lab` | Reads one experiment in full: intent, code, log, versions |
| `save-lab` | Creates or edits like a save (with a description and the original instruction), or sets the measuring |
| `set-lab-status` | Turns an experiment on, off or archives it |
| `rollback-lab` | Puts the code back to an older version without losing history |
| `note-lab` | Writes an observation, result or decision to the log |
| `export-lab` | Exports the full package or the short text like the **Copy for LLM** button |

::: caution Code written by Claude runs live too
An experiment Claude creates through MCP runs on the live site just like one you create yourself. Always check the result on the [detail page](blueky-labs-chi-tiet) and know how to press **Off** if something breaks.
:::

If you are the developer, **Copy for LLM** is the quickest way to hand every experiment to Claude before merging. See also the [Labs overview](blueky-labs-tong-quan).
