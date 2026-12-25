# How do I extend Zoho CRM or Zoho Books with custom code?

Extend Zoho CRM or Zoho Books with a function on Catalyst by Zoho. An event or a webhook from the app starts the function, your code does the work, and it calls the app's API with a token from Catalyst Connections. Before you write code, check whether a workflow, a custom field or a built-in integration already does it.

I work on Catalyst at Zoho. This guide is my own and not official documentation.

## How does the app start my code?

| Way | When to use it |
|---|---|
| [Signals](https://docs.catalyst.zoho.com/en/signals/getting-started/introduction/) | Something changed in the app. There are ready events for [Zoho CRM](https://docs.catalyst.zoho.com/en/signals/help/publishers/supported-events/zoho-publishers/zoho-crm/), such as Lead Created, and for [Zoho Books](https://docs.catalyst.zoho.com/en/signals/help/publishers/supported-events/zoho-publishers/zoho-books/), such as Invoice Created |
| A webhook in a CRM workflow rule | You want the conditions of the rule to decide, and to choose the data that is sent |
| A custom button in CRM | A person decides when it runs |
| A [cron](https://docs.catalyst.zoho.com/en/job-scheduling/help/cron/introduction/) with a job function | Nightly checks and comparisons |

[Integration functions](https://docs.catalyst.zoho.com/en/serverless/help/functions/integration-functions/) are a further way, for services that call Catalyst as their backend. The documentation says that they are [not available](https://docs.catalyst.zoho.com/en/serverless/help/functions/introduction/) in the EU, AU, IN and CA data centres at present.

## How does my code call the Zoho API?

Create a [connection](https://docs.catalyst.zoho.com/en/cloud-scale/help/connections/establish-default-connection/) in the Catalyst console, choose the scopes and sign in once. The function then asks for the headers. These lines are from the [README of catalyst-zoho-token-service](https://github.com/srinathpasupathi/catalyst-zoho-token-service/blob/main/README.md):

```js
const { zcAuth } = require('@zcatalyst/auth');
const { Connections } = require('@zcatalyst/connections');

const app = await zcAuth.init(req, { scope: 'admin' });
const { headers } = await new Connections(app).getConnectionCredentials('zoho_crm_read');
const response = await fetch('https://www.zohoapis.com/crm/v8/Leads?fields=Last_Name', { headers });
```

`zoho_crm_read` is the link name of the connection. The API host depends on the data centre of the CRM account, for example `www.zohoapis.eu` in Europe. **This call was not tested with a real Zoho account.** Check first that your connection returns an `Authorization` header.

## What should I be careful with?

- **Scopes.** Choose only what the code needs. A check for duplicates needs no write access.
- **Tokens in logs.** Never log or return what `getConnectionCredentials` gives you. Log an error code instead of the whole error.
- **Loops.** If your function changes a record, that change can start the same rule again. Compare the old and new value before you write.
- **Repeats.** The same event can arrive twice. Put the record ID or the payment ID into a unique column before you act on it.
- **Lost answers.** If a payment was sent to Books and no answer came back, search Books before you send it again.
- **Who may call it.** A webhook address is public. Send a secret in a header, and refuse requests without it.

CRM and Books have API limits of their own, separate from those of Catalyst. For the Catalyst side, see [limits and how to raise them](https://github.com/srinathpasupathi/catalyst-examples/blob/main/limits.md).

## Can I do this without Catalyst?

Often, yes:

- CRM can mark a field as unique and [check for duplicate records](https://help.zoho.com/portal/en/kb/crm/manage-crm-data/duplication-management/articles/check-duplicate-records) itself.
- Zoho Books has a [Stripe integration](https://www.zoho.com/us/books/help/online-payments/stripe.html) for customers who pay an invoice online.
- CRM has [functions of its own](https://www.zoho.com/crm/developer/docs/functions/), in Deluge, Node.js, Python and Java.

Custom code on Catalyst makes sense when you need your own tables, background jobs, a web page around the data, or a link to a system that has no ready integration.

## Tested examples

- [catalyst-crm-duplicate-phone-check](https://github.com/srinathpasupathi/catalyst-crm-duplicate-phone-check): finds CRM records that share a phone number in different formats
- [catalyst-zoho-crm-web-leads](https://github.com/srinathpasupathi/catalyst-zoho-crm-web-leads): stores a website form, then sends it to CRM as a lead or a note
- [catalyst-stripe-to-zoho-books](https://github.com/srinathpasupathi/catalyst-stripe-to-zoho-books): records Stripe payments and refunds in Books
- [catalyst-zoho-crm-backup](https://github.com/srinathpasupathi/catalyst-zoho-crm-backup): keeps a daily state of chosen CRM records
- [catalyst-zoho-books-payment-reminders](https://github.com/srinathpasupathi/catalyst-zoho-books-payment-reminders): a person approves each payment reminder
- [catalyst-zoho-token-service](https://github.com/srinathpasupathi/catalyst-zoho-token-service): Connections, and a fallback for an existing refresh token

The Catalyst side of these ran live. CRM, Books and Stripe were stand-ins, and no real account was used. Try them with a test organization before you use real records.

Related guides: [Webhooks](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-receive-webhooks.md), [Double bookings](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-prevent-double-bookings-and-duplicates.md), [Internal tools](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-build-an-internal-tool.md)

Event lists and data centre notes checked on 25 December 2026.
