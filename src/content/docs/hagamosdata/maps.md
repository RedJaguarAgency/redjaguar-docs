---
title: Maps
description: Maps of any country by states or municipalities, your own map, circles, points and density.
sidebar:
  order: 10
---

The **Map** kind answers "Where does it happen?". Choose the question **Show where it happens** or the Map kind in the [visualization](/hagamosdata/visualizations/) editor.

## The map

In **Map of** you choose:

- **World (countries).** It comes with the plugin.
- **The states, provinces or municipalities of a country.** Choose the **Country** and the **Level** (states, provinces; or municipalities, districts) and click **Get its map**. It is downloaded once from [geoBoundaries](https://www.geoboundaries.org/) and saved on your site. It can take a minute.
- **Use your own map (GeoJSON):** upload the file, give it a name ("Municipalities of Nicaragua 2024") and who made it, which is shown under the map.

Your pages never ask other servers for anything: the map is served from your site.

### Make the names match

Your column of places must have the names or codes of the countries, states or provinces. If some do not match the map, the editor tells you which. Fix them in [Clean](/hagamosdata/clean/) with **Change a value for another one**, writing them as the map does.

If two municipalities have the same name in different states, write them as "Name, State".

:::note
In some countries, geoBoundaries has an incomplete first level (for example, 12 of 17 departments). The map's name says so: "— incomplete: 12 of 17".
:::

## Four styles

![A density map: where the fires gather, without publishing places.](../../../assets/hagamosdata/en/maps.jpg)

| Style | What for |
|---|---|
| **Colored regions** | Each region is colored by its value: darker is more. Good to see where; to compare exact values, bars read better. |
| **Circles** | A circle on each region, bigger when there is more. Better for counts: a big country does not look "worse" because of its size. |
| **Points** | One point per row, with two number columns: **Latitude** and **Longitude**. Optional: the name of each point and a color per group. |
| **Density** | Where the rows with latitude and longitude gather, in a grid of colors. |

:::caution[Points and sensitive data]
The map of **points publishes places**: the latitude and longitude of each row. Do not use it with sensitive data (victims, people at risk, addresses). Use **density**: it only publishes how many rows there are in each cell of the grid, rounds the area to that grid and hides cells with fewer than 3 rows.
:::
