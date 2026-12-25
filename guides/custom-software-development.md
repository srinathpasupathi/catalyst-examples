# Can I use Catalyst by Zoho for custom software development?

Yes. Catalyst by Zoho hosts the code, database, files, sign-in and scheduled jobs of a custom app in one project. Agencies, freelancers and in-house teams can start from a tested example, change it for one client, test it in Development, and promote it to Production. Check first whether a finished product already does the job.

I work on Catalyst at Zoho. This guide is my own and not official documentation.

## Which example is closest to what my client asks for?

| The client asks for | Start from | What to know first |
|---|---|---|
| Approvals | [catalyst-expense-approvals](https://github.com/srinathpasupathi/catalyst-expense-approvals), [catalyst-leave-requests](https://github.com/srinathpasupathi/catalyst-leave-requests), [catalyst-workflow-steps](https://github.com/srinathpasupathi/catalyst-workflow-steps) for several steps | In the first two, the pages after sign-in ran only on a local copy |
| A client portal | [catalyst-client-portal](https://github.com/srinathpasupathi/catalyst-client-portal) | Projects, documents and approvals. People use an access key until you add sign-in |
| A small CRM | [catalyst-simple-crm](https://github.com/srinathpasupathi/catalyst-simple-crm) | Contacts, deals and follow-ups. Compare with Zoho CRM and Bigin first |
| Field service | [catalyst-field-service](https://github.com/srinathpasupathi/catalyst-field-service) | Visits, a checklist, parts and a printable report. Not tested on a real phone |
| Booking | [catalyst-appointment-booking](https://github.com/srinathpasupathi/catalyst-appointment-booking), [catalyst-event-tickets](https://github.com/srinathpasupathi/catalyst-event-tickets) | Two people can want the last place at the same moment |
| Stock and orders | [catalyst-order-inventory](https://github.com/srinathpasupathi/catalyst-order-inventory), [catalyst-fastapi-inventory-api](https://github.com/srinathpasupathi/catalyst-fastapi-inventory-api) | The first is in Node.js, the second in Python |
| Quotes | [catalyst-quote-approval](https://github.com/srinathpasupathi/catalyst-quote-approval) | Records a click and a name. It is not a qualified electronic signature |
| Hiring | [catalyst-job-applications](https://github.com/srinathpasupathi/catalyst-job-applications) | A careers page, stages, notes and CVs. It does not score people |
| Training records | [catalyst-training-tracker](https://github.com/srinathpasupathi/catalyst-training-tracker) | Who is due for which course. No reminders are sent |
| An asset register | [catalyst-asset-tracker](https://github.com/srinathpasupathi/catalyst-asset-tracker) | Check-out, return, due dates and QR labels. One person per asset |
| Contract dates | [catalyst-contract-renewals](https://github.com/srinathpasupathi/catalyst-contract-renewals) | Notice periods and decisions. It sends no messages |
| A support desk | [catalyst-helpdesk](https://github.com/srinathpasupathi/catalyst-helpdesk), [catalyst-knowledge-base](https://github.com/srinathpasupathi/catalyst-knowledge-base) | Tickets, and help articles. Real customer sign-in was not tested in the first |
| Reporting | [catalyst-sales-dashboard](https://github.com/srinathpasupathi/catalyst-sales-dashboard), [catalyst-scheduled-reports](https://github.com/srinathpasupathi/catalyst-scheduled-reports), [catalyst-spreadsheet-export](https://github.com/srinathpasupathi/catalyst-spreadsheet-export) | A page, a summary by email, or an .xlsx file. No real email was sent in the tests |
| Integration between systems | [catalyst-webhook-relay](https://github.com/srinathpasupathi/catalyst-webhook-relay), [catalyst-csv-import-python](https://github.com/srinathpasupathi/catalyst-csv-import-python) | Retries for events, and checks for files |

The README of each repository says what ran live, what ran only on a local copy, and what was not tested. The Production environment was not part of these tests.

## How does a project go from an example to delivery?

1. **Try it locally.** Run the tests and, where the README offers one, the local copy with sample data.
2. **Agree on the differences.** Write down what must change, and what stays out.
3. **Deploy to [Development](https://docs.catalyst.zoho.com/en/deployment-and-billing/environments/development-environment/).** Create the tables and settings that the README lists.
4. **Let the client test there.** Use invented records. The documentation says that Development should not stand in for Production permanently.
5. **Promote to Production.** The [first deployment](https://docs.catalyst.zoho.com/en/deployment-and-billing/environments/initial-deployment/) takes everything. In [later ones](https://docs.catalyst.zoho.com/en/deployment-and-billing/environments/subsequent-deployment/) you choose the changes and review the differences.
6. **Test again in Production.** Addresses and IDs differ between the environments, so check webhooks, sign-in and schedules.

The CLI deploys only to Development, and [promotion happens in the console](https://docs.catalyst.zoho.com/en/faq/general/deploy-to-production-from-cli-or-ci/), where a payment method is needed. And [records do not move](https://docs.catalyst.zoho.com/en/faq/general/data-missing-in-production/) with a deployment, so plan the import of real data as its own step.

## Who should own the project and pay the bill?

My advice is to create the project in an account that belongs to the client, and to join it as a [collaborator](https://docs.catalyst.zoho.com/en/getting-started/set-up-a-catalyst-project/collaborators/). A project member is added to one project. An admin has access to all projects and can manage billing.

The reason is the hand-over. Only the current Super Admin can [pass on an account](https://docs.catalyst.zoho.com/en/faq/general/take-ownership-of-projects/). A single project can move by export and import, but its data is not included.

If you host several clients in your own account, you get one bill. The console shows [usage per project](https://docs.catalyst.zoho.com/en/faq/billing/billing-usage/), and you divide the cost yourself.

## What belongs in the hand-over?

- The source code in a repository of the client.
- The names of the Super Admin, the admins and the project members, and a date to remove your own access.
- A list of tables, buckets, schedules, connections and environment variable names. Give the secret values separately, and replace them after the hand-over.
- The domain and the sender address for email.
- [Budgets](https://docs.catalyst.zoho.com/en/faq/billing/usage-per-function-and-billing-api/) with an email alert to the client.
- One export of the data that somebody has opened.
- The known gaps and the licences. The examples here use the MIT licence.

## How do I estimate the cost for a client?

Follow the [official steps](https://docs.catalyst.zoho.com/en/faq/billing/estimate-monthly-cost/):

1. List the services the app uses, and the calls, storage and emails you expect in a month.
2. Look up each unit price on the [pricing page](https://catalyst.zoho.com/pricing.html), and subtract the [free tier](https://docs.catalyst.zoho.com/en/deployment-and-billing/billing/free-tier/).
3. Count your test traffic too. [Development usage is billed](https://docs.catalyst.zoho.com/en/faq/billing/development-environment-billing/) beyond the free tier.
4. After some weeks of real use, compare with the forecast in the billing settings.

Service limits belong in the estimate as well. They are defaults, and support@zohocatalyst.com can be asked about a higher one. The [limits page](https://github.com/srinathpasupathi/catalyst-examples/blob/main/limits.md) has the list.

## When is low-code or a finished product the better choice?

- **Mostly forms, lists and approvals:** [Zoho Creator](https://www.zoho.com/creator/) is a low-code tool for this, and the client can change more of it without you.
- **A standard process:** look at [Zoho Desk](https://www.zoho.com/desk/) for support, [Zoho FSM](https://www.zoho.com/fsm/) for field service, [Zoho Bookings](https://www.zoho.com/bookings/) for appointments, [Zoho Recruit](https://www.zoho.com/recruit/) for hiring and [Zoho Inventory](https://www.zoho.com/inventory/) for stock.
- **Nobody to maintain code:** custom software needs updates after delivery. Without a budget for that, do not build it.

Custom code fits when the rule itself is unusual, when several systems must agree, or when outside users need a page of their own.

## How does a coding agent fit in?

Each example has a `PROMPT.md` with a prompt to paste, and an `AGENTS.md` with the commands and rules for that repository. Give the agent the closest example and your list of differences. Ask for a test for each new rule.

You still review the access checks, run the tests, and look at the app as two different users. Never paste client data or secrets into a prompt.

## Tested examples

- [catalyst-quote-approval](https://github.com/srinathpasupathi/catalyst-quote-approval): a quote behind a private link, accepted or declined once
- [catalyst-order-inventory](https://github.com/srinathpasupathi/catalyst-order-inventory): stock that is reserved, held and given back
- [catalyst-appointment-booking](https://github.com/srinathpasupathi/catalyst-appointment-booking): time slots that cannot be booked twice
- [catalyst-webhook-relay](https://github.com/srinathpasupathi/catalyst-webhook-relay): signed events, retries and replay

Related guides: [Internal tools](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-build-an-internal-tool.md), [Coding agents](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-use-catalyst-with-coding-agents.md), [Zoho apps use cases](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/zoho-apps-use-cases.md)

Documentation and example READMEs checked on 25 December 2026.
