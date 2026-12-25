# How do I write ZCQL queries on Catalyst by Zoho?

ZCQL is the query language of the Data Store in Catalyst by Zoho, and it looks like SQL. Write `SELECT`, `INSERT`, `UPDATE` and `DELETE` as usual. Remember three differences: the wildcard in `LIKE` is `*`, a query returns up to 300 rows by default, and numbers come back as text.

I work on Catalyst at Zoho. This guide is my own and not official documentation.

## What does the syntax look like?

| Task | Query |
|---|---|
| Some columns | `SELECT ROWID, title FROM Products` |
| Filter | `SELECT * FROM Products WHERE in_stock = true AND price_cents < 2000` |
| List of values | `SELECT * FROM Tickets WHERE ticket_status IN ('open','waiting')` |
| Empty or filled | `WHERE note IS NULL`, `WHERE note IS NOT NULL` |
| Sort | `SELECT * FROM Products ORDER BY title ASC, ROWID DESC` |
| First 20 rows | `SELECT * FROM Products LIMIT 20` |
| Next 20 rows | `SELECT * FROM Products ORDER BY ROWID ASC LIMIT 21,20` |
| Contains a word | `SELECT * FROM Products WHERE title LIKE '*mug*'` |
| Count | `SELECT COUNT(ROWID) FROM Products` |
| Count for each group | `SELECT idea_id, COUNT(ROWID) FROM Votes GROUP BY idea_id` |
| Different values | `SELECT DISTINCT category FROM Products` |
| Range of numbers | `SELECT * FROM Products WHERE price_cents BETWEEN 500 AND 2000` |
| Insert | `INSERT INTO Products (sku, title) VALUES ('MUG-1', 'Blue mug')` |
| Update | `UPDATE Products SET title = 'Red mug' WHERE ROWID = 123` |
| Delete | `DELETE FROM Products WHERE ROWID = 123` |

The syntax is from the documentation of [SELECT](https://docs.catalyst.zoho.com/en/cloud-scale/help/zcql/select/), [WHERE](https://docs.catalyst.zoho.com/en/cloud-scale/help/zcql/where/), [INSERT](https://docs.catalyst.zoho.com/en/cloud-scale/help/zcql/insert/), [UPDATE](https://docs.catalyst.zoho.com/en/cloud-scale/help/zcql/update/) and [DELETE](https://docs.catalyst.zoho.com/en/cloud-scale/help/zcql/delete/). `BETWEEN` is for Int and Double columns only. `INSERT`, `BETWEEN`, `DISTINCT`, `HAVING`, joins and subqueries were read there and not run for this page.

## How do I run a query from code?

From [`store.js`](https://github.com/srinathpasupathi/catalyst-crud-quickstart/blob/main/functions/products_api/store.js) in catalyst-crud-quickstart:

```js
      const where = q ? ` WHERE title LIKE ${quote(`*${q}*`)}` : '';
      const first = (page - 1) * limit + 1; // LIMIT first,count: the first row is number 1.
      const rows = await datastore.executeZCQLQuery(
        // One row more than asked for tells whether there is a next page. A query returns 300 rows at most.
        `SELECT ROWID, sku, title, price_cents, in_stock FROM ${TABLE}${where} ORDER BY sku ASC LIMIT ${first},${limit + 1}`,
      );
      // Each row is wrapped in the table name.
      const products = rows.map((row) => toProduct(row[TABLE]));
```

By default, that is: 300 rows is a starting value, and not a fixed limit. You can also try a query in the [ZCQL console](https://docs.catalyst.zoho.com/en/cloud-scale/help/zcql/zcql-console/). To insert one row from code, `table.insertRow(row)` avoids quoting.

## How do I escape a value?

`executeZCQLQuery` takes one string and has no bound parameters. Put text in single quotes and double each single quote inside it, so O'Brien becomes `'O''Brien'`:

```js
const quote = (text) => `'${text.replaceAll("'", "''")}'`;
```

Check a value as strictly as you can before that. For IDs, allow only the characters they can have. Convert numbers with `Number()`. Never put a table or column name from a request into a query. A name that consists of digits needs [backticks](https://docs.catalyst.zoho.com/en/cloud-scale/help/zcql/select/).

## How do I read more than 300 rows?

Without `LIMIT`, a query on a table with 407 rows returned 300 and no error. `LIMIT 301` is refused. Remember the last ROWID and ask for the rows after it:

```sql
SELECT ROWID, title FROM Products WHERE ROWID > 0 ORDER BY ROWID ASC LIMIT 300
```

Replace 0 with the last ROWID of each page, and stop when fewer than 300 rows come back. This is the pattern in [catalyst-spreadsheet-export](https://github.com/srinathpasupathi/catalyst-spreadsheet-export). Keep ROWIDs as text, because they are too large for a JavaScript number.

With `LIMIT first,count`, the first row was number 1 when measured on 25 December 2026, and 0 gave the same result as 1. Pages of 300 therefore start at 1, 301 and 601. End the sort with `ROWID`, so rows with equal values keep their order between pages. ROWID order is not the order of insertion.

## How does LIKE work?

- [`*` stands for any text and `?` for one character](https://docs.catalyst.zoho.com/en/cloud-scale/help/zcql/where/). `%` finds nothing and gives no error.
- Upper and lower case and accents make no difference.
- An `ü` can be stored as one character or as two. Call `normalize('NFC')` before you save and before you search.

## How do I filter by date?

Date values are text in single quotes, such as [`WHERE ShowDate = '2018-07-14'`](https://docs.catalyst.zoho.com/en/cloud-scale/help/zcql/where/).

`CREATEDTIME` and `MODIFIEDTIME` are filled in for you and can be used in `ORDER BY`. They look like `2026-12-25 08:40:07:706`, in the time zone of the project. The colon before the milliseconds means that `new Date()` cannot read them.

For your own times, a BigInt column with epoch milliseconds is easier to compare. [catalyst-scheduled-reports](https://github.com/srinathpasupathi/catalyst-scheduled-reports) selects one day like this:

```js
          `WHERE occurred_at >= ${Number(startMs)} AND occurred_at < ${Number(endMs)} AND ROWID > ${rowId(after)} ` +
```

## How do I join two tables?

Joins need a [relationship between the tables](https://docs.catalyst.zoho.com/en/cloud-scale/help/zcql/joins/): one has a foreign key column that holds the ROWID of the other.

```sql
SELECT Orders.total_cents, Customers.name
FROM Orders INNER JOIN Customers ON Orders.customer_id = Customers.ROWID
```

`INNER JOIN` and `LEFT JOIN` exist. A query can have four joins by default, with one condition each. Write the table name before every column.

## In which types do values come back?

| Column | You get | What to do |
|---|---|---|
| Int, BigInt, ROWID | text, `"5"` | `Number()` for small numbers, text for ROWID |
| Boolean | `true` from ZCQL, `"true"` from `insertRow` | accept both |
| `COUNT(ROWID)` | `{ Products: { 'COUNT(ROWID)': '407' } }` | read the key, then `Number()` |
| System times | text with a colon before the milliseconds | sort by them in the query |

In the query itself, write Booleans [without quotes](https://docs.catalyst.zoho.com/en/cloud-scale/help/zcql/syntax-exceptions/).

## What do UPDATE and DELETE return?

`UPDATE` returns the changed rows, and an empty list means that nothing matched. `DELETE` returns `DELETED_ROWS_COUNT`, which is 0 for a missing row and not an error.

By default, each changes up to 300 rows in one call. Repeat a `DELETE` until fewer than 300 are reported. For an `UPDATE`, choose a condition that no longer matches a changed row, and repeat until the list is empty.

A conditional UPDATE is not a lock. When only one request may win, insert into a unique column.

## What is different from MySQL?

| Topic | ZCQL |
|---|---|
| Wildcards | `*` and `?`, not `%` and `_` |
| First row in `LIMIT` | number 1, not 0 |
| Rows without `LIMIT` | up to 300 by default |
| Columns in one `SELECT` | up to [30 by default](https://docs.catalyst.zoho.com/en/cloud-scale/help/zcql/select/) |
| Conditions in one `WHERE` | up to [five by default](https://docs.catalyst.zoho.com/en/cloud-scale/help/zcql/where/) |
| `AND` with `OR` | In the documentation's example, `A OR B AND C` returns only the row where C is true. MySQL evaluates `AND` first. Use `IN` instead of mixing them |
| Tables and columns | created in the console or through the API, not with a query |
| Transactions | none in the ZCQL documentation |

`=` ignores upper and lower case, but a unique column does not. `mug` and `MUG` can both be stored, and `sku = 'MUG'` finds both. Bring such keys into one case before you save them.

Support can raise some defaults. [How to ask](https://github.com/srinathpasupathi/catalyst-examples/blob/main/limits.md) is on its own page.

## When is ZCQL not the right tool?

- Reports over a lot of data: look at `executeOLAPQuery`, which runs [SELECT queries on the OLAP database](https://docs.catalyst.zoho.com/en/sdk/nodejs/v2/cloud-scale/zcql/execute-zcql-query/).
- One row whose ROWID you know: `table.getRow(id)` is shorter.
- Changes that must succeed or fail together: use a database with transactions.

## Tested examples

- [catalyst-crud-quickstart](https://github.com/srinathpasupathi/catalyst-crud-quickstart): search, pages and quoting
- [catalyst-feedback-board](https://github.com/srinathpasupathi/catalyst-feedback-board): counts with `GROUP BY`
- [catalyst-telegram-bot](https://github.com/srinathpasupathi/catalyst-telegram-bot): `UPDATE` and its result

Related guides: [Error messages](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/catalyst-error-messages.md), [Duplicates and double bookings](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-prevent-double-bookings-and-duplicates.md), [CSV and Excel](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-import-and-export-csv-and-excel.md)

Syntax and results checked on 25 December 2026.
