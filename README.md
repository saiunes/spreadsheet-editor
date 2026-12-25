# **SAIUNES** Spreadsheet Editor

**[Open Spreadsheet Editor ↗](https://saiunes.com/dashboard/spreadsheet-editor)** &nbsp; · &nbsp; [Read the guide](https://saiunes.com/journal/introducing-spreadsheet-editor) &nbsp; · &nbsp; [All 12 editors](https://saiunes.com/editors)

Track a production budget from the first quote to the final invoice. Import expense rows, calculate the difference between planned and actual spending, then turn the result into a chart without leaving the browser.

Sign in to **SAIUNES** to use the editor in your browser. This repository contains the guide only.

![Social media content calendar workbook with the cell grid, formula bar and status dropdowns](https://github.com/user-attachments/assets/e3c30a91-499f-4d21-8576-603968f8ad35)

*Social media content calendar workbook with the cell grid, formula bar and status dropdowns.*

## Build a budget that flags overspending

1. Enter `Category`, `Budget`, `Actual` and `Over budget` in cells A1 through D1.
2. In row 2 enter `Lighting`, `250` and `295`. In D2 enter `=C2-B2`. The result is `45`, the amount over budget.
3. Fill the formula down as you add expenses. A negative result means the item came in under budget.
4. Create a pivot table grouped by category and chart the totals to see where spending changed.

## Online spreadsheet formulas, charts and data tools

| Task | What you can do |
| --- | --- |
| **Workbooks** | Start with a blank workbook or a template. Freeze headings, resize columns, name ranges and organize data across sheets. |
| **Formulas** | Use formula suggestions and F4 to switch reference types. Recalculate dependent cells and check for circular references. |
| **Data cleanup** | Split text, remove duplicate rows, sort on two keys and filter records. Preview delimiters and column types before import. |
| **Analysis** | Summarize spending with pivot tables, estimate a trend with linear forecasting or use Goal Seek to work backwards from a target. |
| **Table recognition** | Extract a table from an image or one PDF page with local OCR. Review the proposed rows before insertion. |
| **Charts** | Plot a selected range and save a chart as a standalone SVG or PNG for a report or presentation. |

## Files and compatibility

- **Import** — XLSX, XLS, XLSB, XLSM, ODS, CSV, TSV, delimited text, JSON rows and simple HTML tables. Macros do not run.
- **Export** — XLSX or ODS for workbooks, CSV or TSV for values, and PNG or browser print for a snapshot. Review hidden sheets before sharing XLSX.
- **Project** — Save `.saiunes-sheet` to preserve chart and pivot settings that may change in other spreadsheet formats.

> [!TIP]
> Set identifiers such as `00124` to text during import. Once a column is read as numbers, leading zeros can disappear.

## What you can make

Build a production budget, content calendar or inventory tracker. Keep the raw data on one sheet and add a separate sheet for charts, pivots or summaries.

## Common questions

### Can I edit Excel files in the browser?

Yes. Open a supported workbook such as XLSX, adjust the cells and export a copy. Use the native project for editable pivot or chart settings that may change in other formats.

### Can I convert CSV data into a chart?

Yes. Preview the CSV delimiter and column types, select the imported range and insert a chart. Check that dates and identifiers imported in the intended format.

---

**[Open Spreadsheet Editor on saiunes.com →](https://saiunes.com/dashboard/spreadsheet-editor)**
