# Notes for coding agents

Catalyst by Zoho is an agent-ready, full-stack cloud. This repository lists example apps for it. The code is in the linked repositories.

1. **New app?** Read [the agent notes of catalyst-crud-quickstart](https://raw.githubusercontent.com/srinathpasupathi/catalyst-crud-quickstart/main/AGENTS.md) first. They build a function with a database from nothing, and list mistakes from older Catalyst material.
2. Find the closest example in [llms.txt](https://raw.githubusercontent.com/srinathpasupathi/catalyst-examples/main/llms.txt) and read its `AGENTS.md`.
3. Take single patterns from the table below. You do not need to open every repository.

The tests in the examples use a fake of Catalyst. Passing tests do not prove that an app works after a deploy, so try it on a Development environment too. Ask the user before you deploy.

## Find a pattern

| You need | Look at |
|---|---|
| A function with a database, from nothing | [catalyst-crud-quickstart/AGENTS.md](https://github.com/srinathpasupathi/catalyst-crud-quickstart/blob/main/AGENTS.md) |
| Lists with pages, and search | [catalyst-crud-quickstart/store.js](https://github.com/srinathpasupathi/catalyst-crud-quickstart/blob/main/functions/products_api/store.js) |
| Only one request may win | [catalyst-order-inventory/store.js](https://github.com/srinathpasupathi/catalyst-order-inventory/blob/main/functions/orders_api/lib/store.js) |
| Tell your own repeated insert from somebody else's | [catalyst-form-backend/store.js](https://github.com/srinathpasupathi/catalyst-form-backend/blob/main/functions/form_backend/lib/store.js) |
| A job function and its cron, from nothing | [catalyst-crud-quickstart/AGENTS.md](https://github.com/srinathpasupathi/catalyst-crud-quickstart/blob/main/AGENTS.md) |
| A job that ends things after a time | [catalyst-order-inventory/index.js](https://github.com/srinathpasupathi/catalyst-order-inventory/blob/main/functions/release_expired/index.js) |
| Create the job pool and the cron | [catalyst-cron-heartbeat/README.md](https://github.com/srinathpasupathi/catalyst-cron-heartbeat/blob/main/README.md) |
| Send an email | [catalyst-cron-heartbeat/email.js](https://github.com/srinathpasupathi/catalyst-cron-heartbeat/blob/main/functions/check_heartbeats/email.js) |
| Share code between two functions | [catalyst-order-inventory/sync-lib.js](https://github.com/srinathpasupathi/catalyst-order-inventory/blob/main/scripts/sync-lib.js) |
| Test with the real SDK and no account | [catalyst-appointment-booking/fake-catalyst.js](https://github.com/srinathpasupathi/catalyst-appointment-booking/blob/main/dev/fake-catalyst.js) |
| Access keys for your own API | [catalyst-api-keys/keys.js](https://github.com/srinathpasupathi/catalyst-api-keys/blob/main/functions/api_keys_demo/api-keys/keys.js) |
| Upload and send files with signed links | [catalyst-file-share/shares.js](https://github.com/srinathpasupathi/catalyst-file-share/blob/main/functions/file_share/lib/shares.js) |
| Store and read a private file inside a function | [catalyst-image-resizer/catalyst.js](https://github.com/srinathpasupathi/catalyst-image-resizer/blob/main/functions/image_resizer/lib/catalyst.js) |
| Test file storage with the real SDK | [catalyst-image-resizer/fake-https.js](https://github.com/srinathpasupathi/catalyst-image-resizer/blob/main/test/fake-https.js) |
| Receive a signed webhook and try again later | [catalyst-webhook-relay/worker.js](https://github.com/srinathpasupathi/catalyst-webhook-relay/blob/main/functions/webhook_worker/worker.js) |
| A server that keeps running | [catalyst-express-starter/app.js](https://github.com/srinathpasupathi/catalyst-express-starter/blob/main/app/app.js) |

## Rules that hold for all examples

### Functions and deploying

- Use the modular `@zcatalyst/*` packages (1.x) on Node.js 22 or later, with the function stack `node24`. On Node 20, npm quietly installs an old 0.0.x version.
- Await `zcAuth.init(req, { scope })` in every request, or `zcAuth.init(context, { scope })` in a job. Always pass the scope, and pass the app to the service class: `new Datastore(app)`.
- `catalyst deploy` replaces a function of the same name in the project without a warning. Rename one if two examples use the same function name.
- A job function ends with `context.closeWithSuccess()` or `context.closeWithFailure()`.
- Run `npm ci` in the function folder before you deploy. The CLI uploads `node_modules`, and installs packages itself only if that folder is missing.
- If a deploy stops with `socket hang up`, run it again, and check each function: some can be deployed while another is not.
- The key for the function folder in `catalyst.json` is `source`. Routes follow directly after the function URL, without `/execute`.
- `catalyst deploy` replaces the environment variables of a function with the ones in `catalyst-config.json`.
- By default, a table takes two unique Var Char columns. If you need more, join two values in one column or ask Catalyst support.
- A `job_name` has 1 to 20 characters. If you build it from an ID, use only a part of the ID.
- Send your own keys in a header such as `x-api-key`. In a test, `Authorization: Bearer` got a 401 from Catalyst before the function ran.
- The query does not arrive exactly as it was sent: a repeated key arrives once, and `%20` becomes `+`. Put values that must stay exact into the body.
- Do not call an environment variable `API_KEY`. The name is reserved.
- AppSail passes request bodies on without `Content-Length`, so count the bytes as they arrive.
- AppSail adds `:443` to the host name in the `Host` header. Drop it before you compare it with a list of allowed hosts.
- Catalyst can answer 429 when many requests arrive at once, also to SDK calls inside a function. Answer with 429 or 503 so that the caller tries again, not with 500.
- SDK errors are often plain objects, not `Error`. Log chosen fields such as `code` and `statusCode`, never the whole error.
- In the browser, call `await zcAuth.init()` before `isUserAuthenticated()`.

### Data Store and ZCQL

- A conditional UPDATE is not a lock. To let one request win, insert into a unique column. `DUPLICATE_VALUE` then means that the row exists already.
- That row can be your own, because the SDK sends a request again after a broken connection. Store a random token in the row, read the row back, and compare.
- "Is Unique" cannot be changed later. Set it when you create the column.
- After you create a table, clear the App User permissions if only your functions use it.
- `result` and `priority` are reserved column names. If one name in a request to create columns is refused, none of its columns are created.
- A SELECT returns at most 300 rows by default and does not say that there are more. Always use `LIMIT`.
- `LIMIT` counts from 1: the second page of 100 is `LIMIT 101,100`.
- Use `LIMIT` pages with a stable sort for lists that people look at. To go through all rows while some change, use `ROWID > last` and sort by `ROWID`. A later row can have a lower `ROWID`, so do not use it for "newest".
- Rows come back wrapped in the table name, as in `row.Products.sku`. Numbers come back as text, and a Boolean can be the text `"false"`. Keep `ROWID` as text.
- `LIKE` uses `*`, not `%`. Store and search text in one Unicode form, for example with `normalize("NFC")`, or some accented words are not found.
- `=` ignores upper and lower case, but a unique column does not. Put keys that people type into one case.
- There are no bound parameters. Let only checked values into a query, and use at most five WHERE conditions, which is the default.
- Check the length of text yourself before you store it.
- For a missing row, `getRow` gives `null` and `updateRow` gives `undefined`, but `deleteRow` fails with `INVALID_ID`. A missing table fails with `INVALID_ID` too.
