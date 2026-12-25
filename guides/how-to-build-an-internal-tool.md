# How do I build an internal tool on Catalyst by Zoho?

Start from an example that is close to your process, such as approvals, leave, a help desk or time tracking. On Catalyst by Zoho such a tool is one function for the rules, a few Data Store tables and a small web page. Decide first who may do what, then change the texts and fields.

I work on Catalyst at Zoho. This guide is my own and not official documentation.

## Which example is closest to my process?

| Process | Example | The rule it protects |
|---|---|---|
| Approve or reject a request | [Expense approvals](https://github.com/srinathpasupathi/catalyst-expense-approvals) | One decision per request, with a reason |
| Spend from a balance | [Leave requests](https://github.com/srinathpasupathi/catalyst-leave-requests) | Never more days than are left |
| Work through a queue | [Help desk](https://github.com/srinathpasupathi/catalyst-helpdesk) | One agent per ticket, private notes stay private |
| Record hours | [Time tracker](https://github.com/srinathpasupathi/catalyst-time-tracker) | One running timer per person, approved weeks stay closed |
| Give out limited places | [Event tickets](https://github.com/srinathpasupathi/catalyst-event-tickets) | No more seats than exist, one check-in per ticket |

Each has a local version with made-up people. Try the process there with a colleague before you create a project.

## How do I make a decision final?

Two managers can open the same request and click at the same time. Write the decision as a new row, with the request ID in a unique column, and treat the request as decided when that row exists. The second manager then gets a clear message.

Keep the old rows as well, because "who approved this, and when?" is the first question in a dispute.

## How do I check who may do what?

Write the rules as plain functions without any database code, so that you can test each one. This list helps for every action:

1. Is the person signed in and active?
2. Does the role allow the action?
3. Does this row belong to the person, the team or the customer?
4. Is it still in the right state, for example pending?
5. Is it somebody else's request? Nobody approves their own.

## Do I need Catalyst Authentication?

For more than a few people, yes. The expense and help desk examples use it. The leave and time examples give each person a secret key, which is simple to start with but has to be handed out and withdrawn by hand. Their READMEs say how to move to accounts.

Real sign-ins were not part of the live tests of any of these repos. The rules behind them were tested, partly live and partly on a local machine. Each README has the exact list.

## What should I think of before colleagues use it?

- **Time zones.** Store moments in UTC, and store a day as a date. A week in London does not have the same hours in March.
- **Export.** People will ask for a spreadsheet. A CSV route from the start is less work than a later one.
- **More than 300 rows.** That is what one ZCQL query returns [by default](https://docs.catalyst.zoho.com/en/cloud-scale/help/zcql/limit/), so read pages. Other defaults are on the [limits page](https://github.com/srinathpasupathi/catalyst-examples/blob/main/limits.md).
- **Unique columns.** By default, a table takes two of type Var Char. Join several values into one key, or use a second table.
- **Leavers.** Switch accounts off and keep their rows.
- **Two environments.** Test changes in Development while people work in [Production](https://docs.catalyst.zoho.com/en/deployment-and-billing/environments/introduction/).

## When should I not write my own tool?

- The process is ordinary and a product exists. For staff, support tickets and expenses there are [Zoho People](https://www.zoho.com/people/), [Zoho Desk](https://www.zoho.com/desk/) and [Zoho Expense](https://www.zoho.com/expense/).
- Nobody on the team can change code later. A form builder such as [Zoho Creator](https://www.zoho.com/creator/) is easier to hand over.
- A shared spreadsheet works, and three people use it. Wait until it hurts.
- Payroll or tax depends on it. Laws differ by country, and these examples know none of them.

Your own tool pays off when the rules are unusual, or when it has to live inside an app that you already have.

## Tested examples

Besides the five in the table:

- [catalyst-audit-log](https://github.com/srinathpasupathi/catalyst-audit-log): a history that shows later changes
- [catalyst-asset-tracker](https://github.com/srinathpasupathi/catalyst-asset-tracker): who has which laptop or key, with due dates
- [catalyst-kanban-board](https://github.com/srinathpasupathi/catalyst-kanban-board): cards that several people edit at the same time
- [catalyst-order-inventory](https://github.com/srinathpasupathi/catalyst-order-inventory): stock and orders
- [catalyst-receipt-ocr](https://github.com/srinathpasupathi/catalyst-receipt-ocr): receipts with a review by a person

Related guides: [Login and roles](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-add-login-and-roles.md), [Double bookings](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-prevent-double-bookings-and-duplicates.md), [CSV and Excel](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-import-and-export-csv-and-excel.md)

READMEs and test results compared on 25 December 2026.
