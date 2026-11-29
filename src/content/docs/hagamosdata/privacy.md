---
title: "Privacy: what is published"
description: Your data stays on your site; each visualization publishes only the numbers it draws.
sidebar:
  order: 16
---

## What stays on your site

- Everything you bring in (files, pasted cells, Google Sheets, tables) is stored in your WordPress. It does not go through Red Jaguar's or anyone else's servers.
- Your full table is **never published**.
- Public pages do not ask other servers for anything: no fonts, no maps, no social network buttons.

## What each visualization publishes

| Kind | What it publishes |
|---|---|
| Almost all (bars, lines, donuts, maps of regions or circles, figures…) | Only the numbers it draws: for example, how many reports there are in each neighborhood. |
| **Density map** | How many rows there are in each cell of a grid. It does not publish places, and hides cells with fewer than 3 rows. |
| **Table**, **scatter**, **timeline** and **map of points** | The values of each row in the columns you chose. The map of points publishes the latitude and longitude of each one. The editor says so. |

With [filters](/hagamosdata/pages/#filters), each visualization also publishes its numbers for each combination of filters, never the rows. When there are many, they go in a separate file in your site's uploads folder (`redjaguar-hagamosdata/public/`), so the page is lighter; they are the same numbers.

:::caution[Sensitive data]
With data about victims, people at risk or small places, do not use the kinds that publish rows. To show where something happens, use the [density map](/hagamosdata/maps/#four-styles) or a map by regions.
:::

## When you fix or delete data

- Visualizations that publish rows (table, scatter, timeline and map of points) change as soon as you save.
- The others may show the previous numbers for a few minutes (usually up to 15) while they are calculated again without anyone having to wait.
- If your site uses a page cache plugin, empty it after removing sensitive data: that plugin keeps those copies, not Hagamos Data.

## Unpublished visualizations

A visualization that is not on any published page yet is only seen by people who use Hagamos Data. Other people with an account on your site (for example, with the Author or Contributor role) only see and can choose the ones that are already public:

- the ones on a published page or post;
- the ones in a published infographic;
- the ones you allowed in other sites.

Instead of the others they see a notice, also in the preview of their drafts.

## Downloads

Visitors can only download what you allow in each visualization: the image and, if you tick it, a CSV with the same numbers it draws.

## Google Sheets

A connected sheet must be shared with a link. Anyone who gets that link can read the whole sheet. See [Bring in data](/hagamosdata/get-data/#connected-google-sheet).

## In other sites

A visualization can only be shown in another site if you allow it in its editor. It is off by default.

## The license

Once a day, the plugin asks Red Jaguar's store whether the license is valid. It only sends the key, the domain and the plugin version. See [How licenses work](/licenses/).

Found a security problem? Write to [roar@redjaguar.agency](mailto:roar@redjaguar.agency). Please do not post it publicly.
