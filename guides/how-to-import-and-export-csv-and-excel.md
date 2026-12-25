# How do I import and export CSV and Excel files on Catalyst by Zoho?

For clean CSV files, use the bulk write and bulk read of Data Store on Catalyst by Zoho, from the CLI or the SDK. If rows need checks and a report, let a job function read the file from Stratus piece by piece. Build Excel files in a job as well, and give people a link that expires.

I work on Catalyst at Zoho. This guide is my own and not official documentation.

## Which way fits my file?

| Case | Way |
|---|---|
| A clean CSV into one table, once | [CLI import](https://docs.catalyst.zoho.com/en/cli/v1/data-store-import-and-export/introduction/) |
| A clean CSV, regularly | [Bulk write](https://docs.catalyst.zoho.com/en/sdk/javascript/v1/cloudscale/datastore/bulk-operations/bulk-write/) from your code |
| Files from customers, with mistakes | A job function that checks each row |
| A whole table as CSV | [Bulk read](https://docs.catalyst.zoho.com/en/sdk/javascript/v1/cloudscale/datastore/bulk-operations/bulk-read/) |
| A few hundred rows for a download button | One request that writes the CSV |
| A large `.xlsx` file | A job that writes it page by page |

By default, one bulk write takes 100,000 rows and one bulk read 200,000. Split larger files, or [ask support](https://github.com/srinathpasupathi/catalyst-examples/blob/main/limits.md).

## How do I import a file that has bad rows?

Do not stop at the first mistake, and do not skip rows in silence. Store the good ones, and write a report with the line number and the reason for each of the others.

The Python example reads the file in pieces of 1 MB, so its size does not matter for the memory. After each part it saves the position as a new row. When little time is left, it submits the next job, which continues from there. In the live test, an import of this kind went over five jobs and created no duplicates.

## How do I avoid duplicates when a file is sent twice?

Make the customer number or SKU a unique column. Store the import and the line number in each row too. When an insert is refused, that tells you whether the row came from this import or was there before.

## Why do some cells turn into formulas?

A spreadsheet can run a cell that starts with `=`, `+`, `-` or `@`. If a customer types such text as a name, it runs on the computer of the person who opens your export. This is the guard from [`functions/time_api/lib/csv.js`](https://github.com/srinathpasupathi/catalyst-time-tracker/blob/main/functions/time_api/lib/csv.js) in catalyst-time-tracker:

```js
const safe = (text) => text.replace(/(^|[;\t\r\n])(\s*)(?=[=+\-@\uFF1D\uFF0B\uFF0D\uFF20])/g, "$1$2'");

const csvCell = (value) => `"${(typeof value === 'number' ? String(value) : safe(String(value))).replaceAll('"', '""')}"`;
const csvRow = (cells) => `${cells.map(csvCell).join(',')}\r\n`;
```

Numbers stay numbers, so `-5` as an amount is not changed. In an `.xlsx` file, write such text with the cell type for text.

## How do I export thousands of rows?

1. The request stores an export row and starts a job. It answers with an ID at once.
2. The job reads the table in pages, ordered by `ROWID`, and continues after the last ID. Page numbers would shift if somebody deletes a row meanwhile.
3. It writes each page to a temporary file and uploads the finished file to [Stratus](https://docs.catalyst.zoho.com/en/cloud-scale/help/stratus/introduction/).
4. The page asks for the status, and gets a link when the file is ready.

The spreadsheet example was run live with 6,200 to 26,000 rows, and compared with the table cell by cell. An export is not a picture of one moment: rows that change while the job runs can appear in the old or the new form.

## What else goes wrong with CSV?

- **Characters.** Excel may show `Ã¼` instead of `ü`. A byte order mark at the start of the file helps.
- **Long numbers.** Spreadsheets round long IDs. Export them as text.
- **Line breaks in a field.** Splitting at each new line breaks the row. Use a CSV parser.
- **Dates.** Write them as `2026-12-25`. Other orders are read differently in different countries.

The files of these examples were read by programs, but were not opened in Excel itself.

## When is a file the wrong way?

If two systems exchange data every day, connect them through an API or an event, and mistakes show up at once. If people want charts and filters, a reporting tool such as [Zoho Analytics](https://www.zoho.com/analytics/) saves them the export.

## Tested examples

- [catalyst-csv-import-python](https://github.com/srinathpasupathi/catalyst-csv-import-python): an import with a report, which continues after a stop
- [catalyst-spreadsheet-export](https://github.com/srinathpasupathi/catalyst-spreadsheet-export): Excel files from a background job
- [catalyst-time-tracker](https://github.com/srinathpasupathi/catalyst-time-tracker): CSV per project for an invoice
- [catalyst-survey](https://github.com/srinathpasupathi/catalyst-survey): answers as CSV

Related guides: [Scheduled jobs](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-run-scheduled-and-background-jobs.md), [Files](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-store-and-share-files.md), [Internal tools](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-build-an-internal-tool.md)

Bulk pages and the CSV code checked on 25 December 2026.
