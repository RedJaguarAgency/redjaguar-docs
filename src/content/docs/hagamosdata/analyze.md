---
title: Analyze
description: A summary of each column, and group and calculate, to find what your data says.
sidebar:
  order: 8
---

The **Analyze** tab of each table is optional. It helps you find what your data says before making charts. It is calculated on the [clean](/hagamosdata/clean/) data.

## Each column at a glance

One card per column, with how many cells have data and how many are empty, and also:

- **Categories and yes / no:** how many different values there are, and the most common ones.
- **Numbers:** lowest, highest, average, median and sum.
- **Dates:** from and to.

## Group and calculate

![Group and calculate: fires by country, largest first.](../../../assets/hagamosdata/en/analyze.jpg)

Like a pivot table: put the rows in groups and calculate something for each group.

1. **Group by:** the column of the groups (for example, Neighborhood). **and also by** adds a second one.
2. **Calculate:** Count rows, Add up, Average, Median, Lowest or Highest, **of** a number column. **Another calculation** adds another column to the result.
3. Options: **% of the total**, **Change vs. the previous period** (when grouping by date), **Include rows without data**, **Order** and **Show** (all or the first 5, 10 or 20).

When grouping by a date, you choose whether it goes by year, month or day.

The **Result** appears below, with a bar on each number.

## What the data says

Below the result, a few sentences calculated with simple rules: the highest and the lowest value, how many times the average, what share of the total the first ones add up to (only when counting or adding up), and how it changed from the first period to the last. Check them and use them as titles or texts for your visualizations.

## Save as a new table

Write a name and click **Save as a new table**. It is a table like any other: you can make visualizations with it.

:::note
A table saved from an analysis does not update by itself when the data changes. Save it again when needed.
:::
