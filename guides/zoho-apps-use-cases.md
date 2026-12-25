# What can I build around Zoho apps with Catalyst?

With Catalyst by Zoho you can add code next to Zoho apps: check new CRM leads, record payments in Books, sort Desk tickets, answer Cliq commands or prepare data for Analytics. An event, a webhook, a button or a schedule starts a function, which calls the API of the app. Look for a built-in feature first.

I work on Catalyst at Zoho. This guide is my own and not official documentation.

**No example here was tested with a real CRM, Books, Desk, Cliq, Creator or Analytics account.** The Zoho side was a stand-in, or is not in the example at all. The README of each example says which Catalyst parts ran live.

## Which use cases fit each app?

"Pattern" means that the example shows the same technique without a Zoho app. You add the API call.

| App | Use case | What starts it | Services | Closest example | Built in? |
|---|---|---|---|---|---|
| CRM | Find leads with the same phone number in another format | Webhook or button | Function, Data Store, Connections | [catalyst-crm-duplicate-phone-check](https://github.com/srinathpasupathi/catalyst-crm-duplicate-phone-check) | Partly: [duplicate check](https://help.zoho.com/portal/en/kb/crm/manage-crm-data/duplication-management/articles/check-duplicate-records) |
| CRM | Turn a form on your own site into a lead, or into a note on a person you know | The form, then a schedule | Function, job function, Data Store, Connections | [catalyst-zoho-crm-web-leads](https://github.com/srinathpasupathi/catalyst-zoho-crm-web-leads) | Yes: [web forms](https://www.zoho.com/crm/web-forms.html) |
| CRM | See what a record said on an earlier day | Schedule | Job function, function, Data Store, Stratus, Connections | [catalyst-zoho-crm-backup](https://github.com/srinathpasupathi/catalyst-zoho-crm-backup) | Yes, for full copies: [data backup](https://www.zoho.com/crm/developer/docs/api/v8/backup-overview.html) |
| Books | Record each Stripe payment and refund once | Webhook from Stripe | Function, job, Data Store, Connections | [catalyst-stripe-to-zoho-books](https://github.com/srinathpasupathi/catalyst-stripe-to-zoho-books) | Partly: [Stripe for online payments](https://www.zoho.com/us/books/help/online-payments/stripe.html) |
| Books | Let a customer accept a quote under your own rules | A private link | Function, Data Store | Pattern: [catalyst-quote-approval](https://github.com/srinathpasupathi/catalyst-quote-approval) | Yes: [accept or decline a quote](https://www.zoho.com/us/books/kb/quotes/allow-your-customers-to-accept-decline-your-quotes.html) |
| Books | Let a person approve each payment reminder | Schedule | Job function, function, Data Store, Connections | [catalyst-zoho-books-payment-reminders](https://github.com/srinathpasupathi/catalyst-zoho-books-payment-reminders) | Partly: [automatic reminders](https://www.zoho.com/us/books/help/settings/reminders.html) |
| Desk | Suggest a category, a priority and a draft reply | [Signals](https://docs.catalyst.zoho.com/en/signals/help/publishers/supported-events/zoho-publishers/zoho-desk/): Ticket Created | Function, Data Store, Connections | Pattern: [catalyst-ai-support-triage](https://github.com/srinathpasupathi/catalyst-ai-support-triage) | Not checked for this guide |
| Desk and Cliq | Alert a channel when a ticket waits too long | Webhook from Desk, then a schedule | Function, job function, Data Store | [catalyst-zoho-desk-cliq-alerts](https://github.com/srinathpasupathi/catalyst-zoho-desk-cliq-alerts) | Partly: [Desk alerts in Cliq](https://www.zoho.com/cliq/zohodesk-integration.html) |
| Cliq | Look up stock with a command | [Slash command](https://www.zoho.com/cliq/help/platform/managingcommands.html) | Function, Data Store | [catalyst-zoho-cliq-command](https://github.com/srinathpasupathi/catalyst-zoho-cliq-command) | Commands are built in. The lookup is yours |
| Creator | Make a PDF of a record from your own HTML | [invokeUrl](https://www.zoho.com/deluge/help/webhook/invokeurl-api-task.html) in a Deluge script | Function, Data Store, SmartBrowz, Stratus | [catalyst-zoho-creator-pdf](https://github.com/srinathpasupathi/catalyst-zoho-creator-pdf) | Partly: [record templates](https://www.zoho.com/creator/help/views/record-summary.html) |
| Analytics | Offer rows from your own table as a CSV feed | [Web feed import](https://www.zoho.com/analytics/help/import-data/feeds.html), on a schedule | Function, Data Store | [catalyst-zoho-analytics-feed](https://github.com/srinathpasupathi/catalyst-zoho-analytics-feed) | Yes, for Zoho data: [CRM connector](https://www.zoho.com/analytics/help/connectors/zoho-crm.html) |
| Inventory | Hold stock for orders from your own shop page | An order, then a schedule | Function, job, Data Store | Pattern: [catalyst-order-inventory](https://github.com/srinathpasupathi/catalyst-order-inventory) | Partly: [low stock alert](https://www.zoho.com/us/inventory/kb/items/item-reorder-notification.html) |
| Survey | Act on a low rating | [Signals](https://docs.catalyst.zoho.com/en/signals/help/publishers/supported-events/zoho-publishers/zoho-survey/): Response Completed | Function, Connections | Pattern: [catalyst-survey](https://github.com/srinathpasupathi/catalyst-survey) | Partly: [notifications](https://www.zoho.com/survey/trigger-survey-notifications.html) |
| Expense | Read receipt photos into your own table | An upload | Function, Zia OCR, Stratus | Pattern: [catalyst-receipt-ocr](https://github.com/srinathpasupathi/catalyst-receipt-ocr) | Compare with [Zoho Expense](https://www.zoho.com/expense/) |

## Which apps can start a function through Signals?

[Signals](https://docs.catalyst.zoho.com/en/signals/help/publishers/create-publisher/zoho-publishers/) lists these Zoho apps as ready publishers: Bigin, Billing, Books, Commerce, CRM, Expense, Inventory, Invoice, Meeting, Survey, Assist, Campaigns, Marketing Automation, Sprints, Backstage, Desk and SalesIQ. The connection between Signals and these apps is authorised internally, so there are no scopes to set for receiving events.

Cliq, Creator, Analytics, People and Recruit were not on that list on the day of this check. For them, use one of these:

- **A call from the app,** such as a Cliq command or `invokeUrl` in Creator.
- **A [custom publisher](https://docs.catalyst.zoho.com/en/signals/help/publishers/create-publisher/custom-publishers/),** which gives you an address for your own events. Development and Production have different addresses.
- **A [cron](https://docs.catalyst.zoho.com/en/job-scheduling/help/cron/introduction/)** that asks the API of the app for changes.

## How does my function write back to the app?

Receiving an event gives no right to change data. For that, create a [connection](https://docs.catalyst.zoho.com/en/cloud-scale/help/connections/introduction/) with only the scopes that the task needs. The guide on [extending CRM and Books](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-extend-zoho-crm-and-books.md) has the code, and the cautions about loops, repeats and lost answers.

These official references describe the other side: [Desk API](https://desk.zoho.com/DeskAPIDocument), [Cliq channel messages](https://www.zoho.com/cliq/help/platform/webhook-tokens.html), [Creator API](https://www.zoho.com/creator/help/api/v2.1/), [Analytics API](https://www.zoho.com/analytics/api/v2/introduction.html) and [People API](https://www.zoho.com/people/api/overview.html).

Zoho apps have their own API limits, and Catalyst has [default limits](https://github.com/srinathpasupathi/catalyst-examples/blob/main/limits.md) of its own. Store the event first and work through it at a steady pace when many records change together.

## What should I test with a real account?

A stand-in proves your own logic. It cannot prove these points, so check them with a test record or a sandbox:

1. The connection returns a token for the right organisation and data centre.
2. The event or webhook has the fields you expect, with the names you expect.
3. A second delivery of the same event changes nothing.
4. An answer that never arrives does not lead to a second record.
5. The function fails in a way that somebody notices.

## When is no code the right answer?

- The last column says "Yes" and the built-in feature covers your rule.
- A workflow rule or a [CRM function](https://www.zoho.com/crm/developer/docs/functions/) in Deluge does the job in a few lines.
- You only move data between apps without rules of your own. [Zoho Flow](https://www.zoho.com/flow/) is made for that.
- You want forms and reports that the team can change. Look at [Zoho Creator](https://www.zoho.com/creator/).

Code on Catalyst fits when the check needs your own data, a library, a page for outside users, or a history that the app does not keep.

## Tested examples

- [catalyst-crm-duplicate-phone-check](https://github.com/srinathpasupathi/catalyst-crm-duplicate-phone-check): phone numbers compared in one format. No real CRM account was used
- [catalyst-stripe-to-zoho-books](https://github.com/srinathpasupathi/catalyst-stripe-to-zoho-books): signed test events and a stand-in for Books. No real Stripe or Books account was used
- [catalyst-zoho-token-service](https://github.com/srinathpasupathi/catalyst-zoho-token-service): one place that hands out Zoho access tokens. Its Zoho side was not tested with a real account

The Catalyst documentation also has tutorials for a [GitHub bot on Cliq](https://docs.catalyst.zoho.com/en/tutorials/githubbot/), a [WorkDrive sync app](https://docs.catalyst.zoho.com/en/tutorials/workdrivesync/) and a [deal prediction with CRM data](https://docs.catalyst.zoho.com/en/tutorials/crm-deal-prediction/).

Related guides: [Internal tools](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-build-an-internal-tool.md), [Webhooks](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-receive-webhooks.md)

Zoho and Catalyst pages opened and checked on 25 December 2026.
