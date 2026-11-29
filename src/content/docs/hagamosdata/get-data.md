---
title: Bring in data
description: Upload an Excel or CSV file, paste cells, connect a Google Sheet or make your table by hand.
sidebar:
  order: 5
---

In the project, click **Bring in data**. Everything you bring in stays on your site. Only what you put in a visualization is published.

## Four ways

| Way | How |
|---|---|
| **Upload a file** | Excel (.xlsx) or CSV. From Google Sheets: File → Download → Microsoft Excel. Your server sets the maximum size, shown below. Click **Upload and preview**. |
| **Paste from a spreadsheet** | Select the cells in Excel or Google Sheets, with their titles, copy them and paste them in the box. Click **Preview**. |
| **Make the table here** | Write the **Table name** and the **Columns, one per line**. Click **Create the table** and fill it by hand. |
| **Connect a Google Sheet** | Paste the **Link of the sheet** and choose **Read it again every** 1, 6 or 24 hours. Click **Read the sheet and preview**. |

A table can have up to 50,000 rows and 100 columns.

## Check your data before bringing it in

![Checking the data before bringing it in: what each row is and the kind of each column.](../../../assets/hagamosdata/en/get-data.jpg)

Before bringing it in, the plugin shows what it found:

- **The first row has the column names:** untick it if your data starts on the first row.
- **Sheet:** if the Excel file has several, choose one.
- **Table name.**
- **What is each row?** (optional): for example "report" and "reports". Charts and questions will then say "reports" instead of "rows".
- **Columns:** for each one, **Bring in** (untick the ones you do not need, such as emails or phone numbers), the **Name**, the **Kind of data**, how it is **Written as** (for dates and numbers) and a few **Examples**.
- **First rows:** how your data looks.

Click **Bring in the data**. If something is wrong, **Cancel and delete the uploaded data**.

### Kinds of data

The plugin guesses the kind of each column. Check it: it decides what you can do with the column later.

| Kind | What for |
|---|---|
| **Text** | Names, descriptions, anything to read. |
| **Category** | A few values that repeat (state, sex, type): good to group and count. |
| **Number** | Amounts you can add up, average or compare. |
| **Date** | Days, months or years: to see how something changes over time. |
| **Yes / No** | Only two answers: yes or no, true or false. |
| **Link** | Web addresses. |

You can change the kind later, in the [table](/hagamosdata/tables/). Your data is never rewritten when you change it.

## Connected Google Sheet

Keep working in your sheet: the table follows it by itself, and your [cleaning steps](/hagamosdata/clean/) are applied again to the new data.

- To be read, the sheet must be shared with "Anyone with the link" or published to the web.
- Each reading replaces the rows with the ones in the sheet. That is why its cells are read-only in the table: fix the data in the sheet or with cleaning steps.
- In the table, the **Follows a Google Sheet** box has **Read the sheet now** and **Stop following the sheet**.

:::caution[Sensitive data]
Anyone who gets the link can read the whole sheet. For sensitive data, connect a copy with only the columns you need.
:::
