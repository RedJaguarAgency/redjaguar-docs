---
title: Clean
description: Fix spaces, names written in different ways and empty or repeated rows, without touching your original data.
sidebar:
  order: 7
---

The **Clean** tab of each table fixes your data with **steps**. Steps are applied in order, top to bottom, on your original data, which **never changes**. You can remove or untick a step whenever you want.

## Problems found

The plugin checks your data and tells you what it found, for example:

- **In "Neighborhood", 6 values seem to be written in different ways.** Open **See them and unify**: each group ("Centro" (54), "centro" (4)) has a **Write them as** box. Untick the ones that are not the same and click **Add the step that unifies them**.
- **Values that do not look like the kind of their column.** Fix them by hand with **Go to the table**, or change the kind of data of the column.

## Cleaning steps

![The Clean tab: problems found, cleaning steps and how the data looks.](../../../assets/hagamosdata/en/clean.jpg)

In **Add a step…** you choose:

| Step | What it does |
|---|---|
| **Remove extra spaces** | At the start, at the end and double ones. |
| **Change capitals** | First letter capitalized, Each Word Capitalized, UPPER CASE or lower case. |
| **Change a value for another one** | For example, "NYC" for "New York City". |
| **Fill empty cells** | With the value you write, in the columns you choose. |
| **Remove rows with empty cells** | When the columns you choose are empty (any or all). |
| **Remove repeated rows** | The ones repeated in the columns you choose; the first one stays. |
| **Keep only some rows** | The ones that meet a condition in a column, for example only one year or one state. |

Each step can be unticked (to see the data without it), moved up, moved down or removed with the ×.

Click **Save the steps** to keep them, or **Discard changes**. If you leave with unsaved steps, the plugin warns you.

## How your data looks

On the right you see the result as you choose: how many rows there were before and how many are left, and how many rows have changed cells. Tick **Show only rows with changes** to check only those, highlighted.

[Visualizations](/hagamosdata/visualizations/) and [Analyze](/hagamosdata/analyze/) always use the clean data.

:::tip[With a Google Sheet]
If the table [follows a Google Sheet](/hagamosdata/get-data/#connected-google-sheet), your steps are applied again each time new data comes in.
:::
