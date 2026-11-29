---
title: Measure the results of a Labs experiment
nav_title: Measure results
description: Set the main event, the share of visitors who see it, the baseline before turning on and the end date, then compare the experiment group with the control group.
---

The **Results** box on the detail page tells you whether the experiment raised what you wanted, instead of relying on a feeling. Labs counts views and how often an event happens, then compares visitors who see the experiment with a control group.

## How to use it

::: steps
@step Open How it is measured
On the detail page, open **How it is measured** in the **Results** box (it opens by itself while no main event is set).

@step Fill in the fields
Fill in **Main event** (the event name the code counts), **Baseline before turning on** (one sentence about the figure before) and **Measure until**. To have a control group, set **Visitors who see it** (%) below 100.

@step Save
Press **Save**. Changing the percentage restarts the comparison.

@step Read the result
The box shows the views of both groups and each event: count, rate per view and difference.
:::

## The fields in How it is measured

| Field | Meaning |
|---|---|
| **Visitors who see it** | Percent of visitors who see the experiment (1 to 100); the rest are the control group |
| **Main event** | The event you want more of, for example `bam-tham-gia` |
| **Measure until** | After this date the experiment shows **Measuring ended** and Labs asks you to decide: keep, change or turn off |
| **Baseline before turning on** | For example: 2 of 10 submissions got feedback within 24 hours |

## The code must count, or there are no numbers

Labs can only compare when your code calls the measuring functions:

- `bkLab.view(number)` when the experiment part appears, for both groups.
- `bkLab.track(number, 'event-name')` on the action you want more of.
- With a control group (below 100%): wrap the JS change in `if (bkLab.on(number)) { … }` and start every CSS rule with `html.bkl-on-number`.

The box reminds you of anything missing, for example **No views are counted, so there is no rate** or **Control group still runs the JS**. Code written by Claude with the sample instructions already includes these calls, see the [sample instructions](blueky-labs-claude).

::: note When a conclusion is possible
Labs only draws a conclusion when each group has at least 100 views; before that the box says **Not enough data yet**. Each group counts at most 20 different event names a day, and an event name can be 40 characters long. Administrators browsing the site are not counted in the figures.
:::

Once the experiment has numbers, [send it to merge](blueky-labs-gop-vao-addon) or write the decision in the note box; the totals for every experiment are in the [Report](blueky-labs-bao-cao).
