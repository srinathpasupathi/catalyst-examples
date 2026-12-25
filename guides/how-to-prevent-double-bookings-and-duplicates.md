# How do I prevent double bookings and duplicate records on Catalyst by Zoho?

On Catalyst by Zoho, insert a row into a Data Store column that is marked Is Unique, and let that insert decide who wins. Do not search first and save afterwards, because two requests can both find a free slot. Store a random owner token in the row, so you recognize your own insert if the answer gets lost.

I work on Catalyst at Zoho. This guide is my own and not official documentation.

## Why is "check, then save" not enough?

Two people open the same free slot at 10:00. Both requests search, both find nothing, and both save. The gap between the search and the save is short, but busy moments hit it.

A conditional UPDATE is not a lock; use an insert into a unique column. The public docs also show no transactions for Data Store. What they do describe is the [IsUnique constraint](https://docs.catalyst.zoho.com/en/cloud-scale/help/data-store/columns/), which rules out duplicate values in a column.

## What does the insert look like?

This part of [`functions/form_backend/lib/store.js`](https://github.com/srinathpasupathi/catalyst-form-backend/blob/main/functions/form_backend/lib/store.js) in catalyst-form-backend stores a form once, however often it is sent:

```js
      try {
        const row = await datastore.table(SUBMISSIONS).insertRow({
          submission_key: s.key,
          owner_token: s.token,
          form_id: s.formId,
          submitted_at: s.submittedAt,
          payload: s.payload,
          notified: s.notified,
        });
        return { isNew: true, rowId: String(row.ROWID) };
      } catch (err) {
        if (!err || err.code !== 'DUPLICATE_VALUE') throw err;
        // The SDK repeats an insert after a network error, so the duplicate can be
        // our own row. The token tells.
        const [row] = await query(SUBMISSIONS,
          `SELECT ROWID, owner_token FROM ${SUBMISSIONS} WHERE submission_key = ${text(s.key)} LIMIT 1`);
        if (!row) throw err;
        return { isNew: row.owner_token === s.token, rowId: String(row.ROWID) };
      }
```

`submission_key` is the unique column. `text()` refuses every value that is not safe in a query.

## What do I put into the unique column?

| You want | Unique value |
|---|---|
| One booking per slot | Resource and start time, such as `room1-2027-02-01T10:00` |
| Bookings of different lengths | One row for each quarter of an hour that the booking covers |
| One order per click | A random key that the page creates once and sends with every retry |
| One run per day | The job name and the date |
| One approval per request | The request ID |
| No overselling | Product and the next number in a list of stock changes |

With several rows per booking, remove the ones you already have when a later one is refused. Then ask the visitor to choose again.

## How sure is this?

Measured on 25 December 2026 in the Development environment: of 20 overlapping inserts with the same value, one succeeded in each of 3 runs. The others failed with `DUPLICATE_VALUE`. The booking example saved one booking in each of 19 rounds with 10 visitors for one slot. These are observations, not a documented guarantee, so test it in your own project. The booking example has a script for that: `npm run race`.

## Which details are easy to miss?

- Set Is Unique when you create the column. The documentation says that it cannot be edited later.
- A unique column sees `Mug` and `mug` as different values, but `=` in ZCQL does not. Put typed keys into one case.
- Use a value without spaces around it, and build times in one time zone, for example UTC.
- Catalyst can answer 429 when many requests arrive together. Such a request did not lose the race. It never took part, so let it try again.
- To free a slot, delete the row or use a new key.

The number of requests at the same time is a default that depends on the component. If your launch day needs more, [ask before it](https://github.com/srinathpasupathi/catalyst-examples/blob/main/limits.md).

## When should I use something else?

- You need several changes to succeed or fail together, such as a transfer between two accounts. Use a database with transactions.
- You need staff calendars, reminders and payments. A finished product such as [Zoho Bookings](https://www.zoho.com/bookings/) has more of that than a pattern does.
- Two similar records are your problem, such as one person with two spellings. A unique column only finds equal values.

## Tested examples

- [catalyst-appointment-booking](https://github.com/srinathpasupathi/catalyst-appointment-booking): slots, services of different lengths and cancellations
- [catalyst-form-backend](https://github.com/srinathpasupathi/catalyst-form-backend): the code above, in a form service
- [catalyst-order-inventory](https://github.com/srinathpasupathi/catalyst-order-inventory): stock as a list of numbered changes
- [catalyst-loyalty-points](https://github.com/srinathpasupathi/catalyst-loyalty-points): points or gift card balances in a ledger
- [catalyst-leave-requests](https://github.com/srinathpasupathi/catalyst-leave-requests): approvals that never use more days than there are

Related guides: [Internal tools](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-build-an-internal-tool.md), [Webhooks](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-receive-webhooks.md)

Column rules and measurements checked on 25 December 2026.
