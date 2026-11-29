---
title: Preview, edit and roll back an experiment
nav_title: Preview and roll back
description: The detail page of one experiment: preview on desktop and phone, read every save, go back to an older version, add notes and mark it as merged.
---

Click an experiment name in the [list](blueky-labs-danh-sach) to open its detail page. This is where you preview, edit, roll back, add notes and decide what happens to the experiment.

## How to use it

::: steps
@step Preview
In the **Try it** bar, enter the page where the experiment shows (change it and press **Go** or Enter), then press **Desktop** to open a new tab or **Phone** to see a 390px frame inside the page.

@step Edit the code
Press **Edit** at the top, change the code, write **What changed** and press **Save**. Every save becomes a new save point.

@step Add a note
Type an observation, a result or a decision in the box right under the header and press **Add note**.

@step Decide
If it did not work, press **Turn off**. If it did, [send it to merge](blueky-labs-gop-vao-addon).
:::

## The header

The header shows the name, status label, addon (with its installed version), source, experiment number and version (for example `#123 · v4`). The buttons:

- **Turn off** / **Turn on**: stops or restarts the code.
- **Merged**: opens **Merged into (addon version)**; press **Turn off and mark merged** once the code is inside the addon.
- **Send to merge** / **Send again**, and **Needs changes** for the developer (see [Send to merge](blueky-labs-gop-vao-addon)).
- **Edit**, and the **Conditions in FluentSnippets** link to set conditions, location and priority.
- **Copy for LLM** and **Full**: for the developer; the full version adds every version's diff and instruction.

The **Hand-over** line below tells who sent it and when, who saw it, where it was tested, why it needs changes and where it was merged; **Copy sent version** copies the text exactly as it was when sent.

## The Try it bar

Besides **Desktop** and **Phone**, a site with Blueky Community also gets **As visitor** (opens the page logged out) and **As member**. Without it the bar tells you to open the page in a private window to see it as a visitor.

## Changes and going back

The **Changes (n)** box lists every save: the version number `v…`, the description, who saved it (with "Claude" when saved through MCP), the time, lines added (+) and removed (−), and the diff of each file. Every older version has a **Go back to this version** button: Labs creates a new version identical to it, so no history is lost.

## Before merging

The collapsible **Before merging** box appears when the code reader finds things worth fixing before the code goes into an addon, for example a site-specific page path, a brand name, a hard-coded colour, Labs counting (`bkLab.track`), a `bk-lab/v1` REST route or `html:has(…)` that slows the page. The same list is part of **Copy for LLM**.

## Notes and status changes

The last box is the log: time, person, note text, and every status change, merge request and change request. The **Results** box sits in the middle of the page: see [Measure results](blueky-labs-do-ket-qua).

::: tip Turning it back on
Turning on an experiment that was off asks for confirmation, because the code runs for everyone right away. A merged or archived experiment no longer has Turn off or Turn on.
:::
