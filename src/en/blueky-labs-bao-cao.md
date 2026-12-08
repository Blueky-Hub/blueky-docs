---
title: Labs report on speed and measurements
nav_title: Labs report
description: "The Report tab of Blueky Labs sums up experiments in progress, waiting and merged, the time of one round and the measurable rate; download CSV or copy for AI."
---

The **Report** view answers "is Labs working for us": how many experiments are finished, how long they take and how many have real measurements. Open it from the **View** select of the [list](blueky-labs-danh-sach).

## How to use it

::: steps
@step Choose a period
Press **7 days**, **30 days** or **All**. If experiments belong to several addons, also pick an addon in the filter (default **All addons**).

@step Read the figures
Read the three groups below, from top to bottom.

@step Export (if needed)
Press **Download CSV** for the table of figures, or **Copy report for AI** to paste the figures and every experiment as text into an AI and ask what to change.
:::

## The parts of the report

**Status**

- **In progress**: the number of experiments, with how many are on and off.
- **Waiting to merge**: the number of requests waiting and how long the oldest has waited.
- **Merged**: the number merged, split by addon.

**Speed and measurement**

- **One round · median**: from the first save to **Merged**, with the fastest and slowest round.
- **Waiting for review · median**: from **Send to merge** to **Merged**.
- **Measurable rate**: how many experiments have a rate per view, how many only count events and how many are not measured. The box turns to a warning when fewer than half have a rate.
- **Labs emails sent**: the number of merge-request and **Merged** emails; a warning shows when many notices arrive in the same minute.

**Tables and chart**

- **Merged and results**: each row has **Experiment**, **Addon · type**, **One round**, **Saves**, **Result**. It shows the 6 longest rounds; press **See all n experiments** to see them all.
- **Labs emails**: one bar per kind of email, sized by the number of notices.
- **Waiting for review**: the experiments waiting, how long, how many times sent and whether they were seen.
- **One round per experiment**: a bar chart with a median line.

The **Result** column only has content once you have [set a main event](blueky-labs-do-ket-qua). You can also hand the report to [Claude](blueky-labs-claude) as the starting point of a question.
