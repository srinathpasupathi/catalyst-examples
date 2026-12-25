# How much does Catalyst by Zoho cost for a small app?

A small app on Catalyst by Zoho can cost nothing while its use stays inside the monthly free tier of the pay-as-you-go model. Once you pass the free amount of one resource, each project with billable activity costs at least USD 5 for that month. The official [pricing page](https://catalyst.zoho.com/pricing.html) decides, not this guide.

I work on Catalyst at Zoho. This guide is my own and not official documentation.

All figures come from the linked official pages and were checked on 25 December 2026.

## What do I pay for?

Each operation has its own [unit](https://docs.catalyst.zoho.com/en/deployment-and-billing/billing/pricing-calculations/):

| Part | Billed by |
|---|---|
| Functions | Execution time and memory size. USD 0.000016 per GB-second |
| AppSail | Minutes that instances run, and memory size |
| Data Store, Cache | Requests, such as one insert. Stored data counts too in Data Store |
| Mail | Emails sent |

There are [two models](https://docs.catalyst.zoho.com/en/faq/billing/pricing-plan/). With pay-as-you-go, you pay after the month for what you used. With a [subscription](https://docs.catalyst.zoho.com/en/deployment-and-billing/billing/subscription-model/), you pay in advance, from USD 10 a month. If a subscription is used up and you do not upgrade, calls to your app fail for the rest of the month.

## What is in the free tier?

The [free tier](https://docs.catalyst.zoho.com/en/deployment-and-billing/billing/free-tier/) belongs to pay-as-you-go and starts again each month. The [full list](https://catalyst.zoho.com/free-tier/) has every amount, for example:

- 25,000 GB-seconds of functions
- 10,000 SELECT requests, 5,000 inserts and 2 GB-days of storage in Data Store
- 5 GB of storage in Stratus
- 100 emails

A function with 128 MB that runs for one second uses 0.125 GB-seconds, so 25,000 GB-seconds are 200,000 such runs. All your projects share these amounts.

## What is the minimum charge?

After you pass the free amount of any resource, [every project with a billable action](https://docs.catalyst.zoho.com/en/faq/billing/minimum-charge-per-project/) is billed at least USD 5 for the month. Only completely empty projects are exempt. What is left of the free tier is then subtracted.

## Does testing cost money?

It can. [Development counts](https://docs.catalyst.zoho.com/en/faq/billing/development-environment-billing/) toward the free tier and the bill like Production.

## How do I estimate my own app?

Follow the [official steps](https://docs.catalyst.zoho.com/en/faq/billing/estimate-monthly-cost/):

1. List what one user action does, such as one call and one insert.
2. Multiply by the actions you expect in a month.
3. Subtract the free amounts, and look up the price of the rest.
4. After a month, compare with **Forecast** under **Settings > Billing > Overview**.

## How do I get a warning before the bill grows?

Set a [budget](https://docs.catalyst.zoho.com/en/deployment-and-billing/billing/billing-settings/) under **Settings > Billing > Budgets**, with email alerts at the percentages you choose. For a single project, it can switch off Production at the threshold. It checks every 30 minutes, so use can go past it.

## What makes a small app expensive by accident?

- **Old test projects.** Each can carry the minimum charge.
- **A schedule that runs too often.** A job every minute runs about 43,000 times in a month.
- **More memory than needed.** Twice the memory costs twice as much per second.
- **Waiting inside a function.** It counts as execution time.
- **Endless retries.** Limit the attempts.
- **An AppSail app that is called now and then.** By default, an instance stays [active for 5 minutes](https://docs.catalyst.zoho.com/en/serverless/help/appsail/appsail-basics/), even for one request.

Technical [limits](https://github.com/srinathpasupathi/catalyst-examples/blob/main/limits.md) are defaults and a separate topic.

## Tested examples

- [catalyst-todo-app](https://github.com/srinathpasupathi/catalyst-todo-app): one function and one table
- [catalyst-cron-heartbeat](https://github.com/srinathpasupathi/catalyst-cron-heartbeat): a small scheduled job

Related guides: [Functions, AppSail or Slate](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/functions-appsail-or-slate.md), [Custom software](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/custom-software-development.md)

Prices and billing rules checked on 25 December 2026.
