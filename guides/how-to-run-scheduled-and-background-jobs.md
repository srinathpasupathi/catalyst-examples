# How do I run scheduled and background jobs on Catalyst by Zoho?

On Catalyst by Zoho, put the work into a job function and start it through Job Scheduling. A cron submits the job at set times, and your own code can submit one whenever a request needs slow work. Both go through a job pool, which queues and runs them. A job function has 15 minutes by default.

I work on Catalyst at Zoho. This guide is my own and not official documentation.

## What are the parts?

| Part | What it is for |
|---|---|
| [Job function](https://docs.catalyst.zoho.com/en/serverless/help/functions/job-functions/) | Your code. It has no public endpoint |
| [Job pool](https://docs.catalyst.zoho.com/en/job-scheduling/help/jobpool/introduction/) | Queues jobs and runs them. Its type is Function, Webhook, Circuit or AppSail |
| [Pre-defined cron](https://docs.catalyst.zoho.com/en/job-scheduling/help/cron/introduction/) | A fixed schedule from the console. It moves to Production with the project |
| Dynamic cron | A schedule that your code creates while it runs. It does not move to Production |

## What does a job function look like?

This is the whole of [`functions/check_heartbeats/index.js`](https://github.com/srinathpasupathi/catalyst-cron-heartbeat/blob/main/functions/check_heartbeats/index.js) from catalyst-cron-heartbeat. In the live test, a cron ran it every 2 minutes, with the email call replaced by a log line:

```js
'use strict';
const { zcAuth } = require('@zcatalyst/auth');
const { runCheck } = require('./checker');
const { readConfig } = require('./config');
const { createStore, describe } = require('./store');

module.exports = async (jobRequest, context) => {
  try {
    // Admin scope: a scheduled job has no signed-in user.
    const app = await zcAuth.init(context, { scope: 'admin' });
    const summary = await runCheck({ store: createStore(app), config: readConfig(process.env) });
    console.log('Run finished:', JSON.stringify(summary));
    if (summary.errors.length) context.closeWithFailure();
    else context.closeWithSuccess();
  } catch (error) {
    console.error('Run failed:', describe(error));
    context.closeWithFailure();
  }
};
```

Two details differ from an HTTP function: `init` takes `context`, and the job must report success or failure itself.

## How do I put it on a schedule?

1. Set `"type": "job"` in the function's `catalyst-config.json` and deploy it.
2. In the console, open Job Scheduling and [create a job pool](https://docs.catalyst.zoho.com/en/job-scheduling/help/implementation/create-jobpool/) of type Function. Give it more memory than the function has.
3. [Create a pre-defined cron](https://docs.catalyst.zoho.com/en/job-scheduling/help/implementation/submit-job-predefined-cron/) for that pool. Choose the time zone and the number of retries there.
4. Read the function's log after the first run.

## How do I answer a request now and finish the work later?

Store the request in a table, submit a job, and answer with 202 or a short message. The job reads the row, does the work and saves the result. This is the pattern for slash commands, exports and imports, because an [Advanced I/O function](https://docs.catalyst.zoho.com/en/serverless/help/functions/advanced-io/) has only 30 seconds by default.

## What if a job runs twice or stops halfway?

Plan for both.

- **Twice:** retries and long runs can overlap. Before the work, insert a row for this period into a unique column, such as `daily-2026-12-25`. If the insert is refused, another run has it.
- **Halfway:** save the position after each batch. When little time is left, submit the next job and end. `context.getRemainingExecutionTimeMs()` says how long you have.
- **Not at all:** a job that never starts writes no error. Let it call a heartbeat address at the end, and get an alert when the call is missing.

Need longer runs or more pool memory? Start with [the page about limits](https://github.com/srinathpasupathi/catalyst-examples/blob/main/limits.md).

## When is a scheduled job the wrong tool?

- To react to a new record in a Zoho app or in Data Store, use [Signals](https://docs.catalyst.zoho.com/en/signals/getting-started/introduction/) instead of asking every minute.
- If you only have to call an address on a schedule, a Webhook job pool does it without a job function.
- For work that needs hours without a natural place to pause, use a machine that you control.

## Tested examples

- [catalyst-cron-heartbeat](https://github.com/srinathpasupathi/catalyst-cron-heartbeat): an alert when a job did not run
- [catalyst-scheduled-reports](https://github.com/srinathpasupathi/catalyst-scheduled-reports): one report per day or week
- [catalyst-slack-slow-command](https://github.com/srinathpasupathi/catalyst-slack-slow-command): answer first, work later
- [catalyst-csv-import-python](https://github.com/srinathpasupathi/catalyst-csv-import-python): a Python import that continues in the next job
- [catalyst-spreadsheet-export](https://github.com/srinathpasupathi/catalyst-spreadsheet-export): an Excel file made in the background
- [catalyst-workflow-steps](https://github.com/srinathpasupathi/catalyst-workflow-steps): several steps that wait for an approval and can be undone

No real email was sent in the tests of the first two.

Related guides: [Email](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-send-email.md), [CSV and Excel](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-import-and-export-csv-and-excel.md), [Webhooks](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-receive-webhooks.md)

Job Scheduling pages and the sample checked on 25 December 2026.
