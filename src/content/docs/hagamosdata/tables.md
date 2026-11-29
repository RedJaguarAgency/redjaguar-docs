---
title: Tables
description: Your data in rows and columns, its name and source, and the filters for the public.
sidebar:
  order: 6
---

A **table** is your data in rows and columns, as it came in. Each table has three tabs: **Data**, [Clean](/hagamosdata/clean/) and [Analyze](/hagamosdata/analyze/).

## Data tab

![The Data tab of a table, with the pencil on each column.](../../../assets/hagamosdata/en/table.jpg)

- **Correct a cell:** click it, type and leave the cell. It saves by itself.
- **Change a column:** click its name (it has a pencil). You can change the **Name** and the **Kind of data**, or use **Guess from the values**. Then **Save column**. **Delete column** is there too.
- **Add row** and **Add column**, above the table. The × at the end of each row deletes it.
- If the table [follows a Google Sheet](/hagamosdata/get-data/#connected-google-sheet), its cells are read-only: changes are made in the sheet.
- **Orange cells:** they do not look like the kind of data of their column (for example, "n/a" in a number column). Fix them here or in Clean. Above the table you see how many there are on the page.

The table shows 100 rows at a time.

:::tip
To fix many cells at once without touching the original, use [Clean](/hagamosdata/clean/).
:::

## Name and source

Below the table. Saying where the data comes from makes your visualizations trustworthy: the source is shown under each one.

- **Table name**
- **Who published the data**, for example: National Water Commission
- **Link to the original data**
- **Date you got it**
- **License or terms of use**, for example: CC BY 4.0, open data
- **Each row is one…** (singular) and **…and many of them are** (plural), for example "fire" and "fires". Charts and questions use these words instead of "rows".

## Filters for the public

In the same box, choose up to two columns (**Filter 1** and **Filter 2**) of categories, yes / no or dates. Visitors of a page with these filters can see one year, one country or one kind, and every chart of that table changes at once.

Put them on a page with **Create a page** (by question) or with the code shown there, for example `[hagamosdata_filtros tabla="3"]`. See [On your site](/hagamosdata/pages/#filters).

## Delete a table

At the end, **Delete the table**: tick **Yes, delete this table and its rows** and confirm. This cannot be undone.
