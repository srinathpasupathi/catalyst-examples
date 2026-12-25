# What do Catalyst by Zoho error messages mean, and how do I fix them?

Most Catalyst by Zoho errors carry a code and a message. `DUPLICATE_VALUE` means that a unique column refused a value, `INVALID_ID` that a row or table does not exist, and `TOO_MANY_REQUESTS` that too many calls ran at once. Find your exact message below, with its cause and a fix.

I work on Catalyst at Zoho. This guide is my own and not official documentation.

Entries that link to the documentation come from there. The others were seen while testing the published examples in the Development environment, up to 25 December 2026. Wording can change.

## What do Data Store and ZCQL errors mean?

### `DUPLICATE_VALUE`

Status 409. A [unique column](https://docs.catalyst.zoho.com/en/cloud-scale/help/data-store/columns/) already has this value. Catch the code and answer 409 yourself, as [`store.js`](https://github.com/srinathpasupathi/catalyst-crud-quickstart/blob/main/functions/products_api/store.js) in catalyst-crud-quickstart does:

```js
function duplicateSku(err) {
  throw err?.code === 'DUPLICATE_VALUE' ? new ApiError(409, 'duplicate_sku', 'Another product has this sku') : err;
}
```

After a broken connection, the SDK can send an insert again, so the row in your way can be your own. Store a random token in the row and compare it.

### `INVALID_ID`

Status 404. `deleteRow` got a ROWID that does not exist, or the table name is wrong. Check the table name first. `getRow` gives `null` for a missing row instead of failing.

### `MANDATORY_MISSING`

Status 403, although it has nothing to do with permissions. The insert has no value for a mandatory column.

### `Reached max number of columns of Unique varchar type`

Code `INVALID_OPERATION`. By default, a table takes two unique Var Char columns. None of the columns in the refused call are created, so send the others again. Put two values into one unique column, such as `event:email`, or ask support for more.

### `Column name cannot contain reserved keywords`

A column has a reserved name, such as `priority` or `result`. Choose another one, such as `ticket_priority`. If a request creates several columns and one name is refused, none of them are created.

### `ZCQL CANNOT HAVE MORE THAN 300 ROWS in LIMIT`

By default, one query returns up to [300 rows](https://docs.catalyst.zoho.com/en/cloud-scale/help/zcql/select/). Read in pages, with `LIMIT 1,300`, then `LIMIT 301,300`. The first row is number 1.

### `ZCQL QUERY ERROR`

Status 400. In the test, the query named a table that does not exist. Check the name, then the syntax, and run the query in the [ZCQL console](https://docs.catalyst.zoho.com/en/cloud-scale/help/zcql/zcql-console/) on its own.

## Why is my request refused before my code runs?

### `TOO_MANY_REQUESTS`, or `Concurrency limit reached for the feature FUNCTIONS`

Status 429. Too many calls ran at the same moment for the current limit of the project. Try again with a short, growing pause. With [`FUNCTIONS`](https://docs.catalyst.zoho.com/en/faq/serverless/functions-concurrency/) in the message, the calls to your function were too many. With [`COMPONENT`](https://docs.catalyst.zoho.com/en/faq/cloud-scale/component-concurrency-limit-reached/), it was Data Store or NoSQL. The limit for functions is lower in Development than in Production. Before a launch, [ask for a higher limit](https://docs.catalyst.zoho.com/en/faq/general/raise-concurrency-or-rate-limit/), and name the project ID, the environment and the data centre.

### `Number of API requests exceeded the threshold limit`

A Signals custom event URL got more than 500 requests in a minute, the threshold by default. It stays locked for 60 seconds. [Send events in batches](https://docs.catalyst.zoho.com/en/faq/signals/custom-event-url-too-many-requests/).

### 401 when I send `Authorization: Bearer`

Catalyst answers this itself for functions, so your own token never reaches the code. Send it in a header of your own, such as `x-api-key`. AppSail apps do receive the header.

### `404 Invalid URL`

API Gateway is on, but no API exists for this function or page. [Create one, or switch the gateway off](https://docs.catalyst.zoho.com/en/faq/cloud-scale/apig-404/).

### `No 'Access-Control-Allow-Origin' header is present`

The site is not an authorized domain. Add its host name with [CORS switched on](https://docs.catalyst.zoho.com/en/cloud-scale/help/authentication/whitelisting/authorized-domains/implementation/).

### `Access-Control-Allow-Origin` appears twice

Your function sets the header, and Catalyst adds it for authorized domains too. Browsers refuse the answer. Remove it from your code.

### `EXECUTION_TIME_EXCEEDED`

Status 408: the request ran too long. Answer at once and continue in a [job](https://docs.catalyst.zoho.com/en/serverless/help/functions/job-functions/).

## Why does my function or job fail?

### The right status, but no JSON body

Seen with Python functions that answered `POST`, `PUT` or `DELETE` without reading the request body. Read it before every answer, also when you refuse the request. [`main.py`](https://github.com/srinathpasupathi/catalyst-python-function-starter/blob/main/functions/products_api/main.py) in catalyst-python-function-starter reads the rest in pieces.

### `Basic I/O execution time exceeded`

The function never reached `context.close()`, an exception was not caught, or a module is missing. See the [FAQ](https://docs.catalyst.zoho.com/en/faq/serverless/basicio-time-exceeded/).

### `(intermediate value).default is not a function`

The Node.js file exports nothing. Add [`module.exports`](https://docs.catalyst.zoho.com/en/faq/serverless/not-node-functions/).

### `missing user credentials`

The SDK was started without a scope or with `user`, and nobody is signed in. For a public endpoint, webhook or job, check the caller yourself and then use `zcAuth.init(req, { scope: 'admin' })`, with `context` instead of `req` in a job.

### `job_name should be within 1-20 char length`

Code `INVALID_INPUT`. Often the name contains a whole ID. Use a short piece of it, and put the full ID into `params`.

### `No such User with the given id exists`

This came from SmartBrowz when a PDF was requested. Open SmartBrowz in the console and click **Start Exploring** once.

### Mail fails because verification is pending

The sender address and its domain both have to be verified, and the domain needs its [SPF and DKIM records](https://docs.catalyst.zoho.com/en/faq/cloud-scale/mail-sender-verification-pending/).

## Why does my deploy fail?

### `socket hang up`

The connection broke during the deploy. Run the deploy again, and check each function: one can be live while another is not.

### Slate build failed, but the exit code is 0

`catalyst deploy slate` prints `Build ended with status: Failed` and still exits with 0. The last good build stays online. In CI, search the output for that line. Run `npm run build` on your machine to see the reason.

### `You have reached the maximum number of deployed apps for this project`

This is the default number of Slate apps. Delete one that you no longer need, or ask support for more.

### `You have reached the max limit of your current API Limit for AppSail`

The same for AppSail, with [five services by default](https://docs.catalyst.zoho.com/en/faq/serverless/appsail-api-limit-reached/).

### `Execution failed. Please check the startup command or port.`

No process listens on the port. Read `X_ZOHO_CATALYST_LISTEN_PORT`, listen on `0.0.0.0`, and start [within 10 seconds](https://docs.catalyst.zoho.com/en/faq/serverless/appsail-execution-failed/), the time an app has by default.

### `pydantic_core._pydantic_core` cannot be imported

The AppSail upload has the Mac or Windows build of a package with compiled code. The CLI does not run `pip` for AppSail. Download Linux builds, as [this README](https://github.com/srinathpasupathi/catalyst-python-mcp-server#readme) shows.

### `HTTP Error: 409 - The given function_name already exists`

[Rename yours or delete the other one](https://docs.catalyst.zoho.com/en/faq/serverless/function-name-exists/).

### `HTTP Error: 401. You do not have privileges to access this project`

`catalyst init` found a project of another account in this folder or one above it. Look for a hidden [`.catalystrc`](https://docs.catalyst.zoho.com/en/faq/cli/cli-init-error-401/).

### `Cannot have different name than ...`

A project has one web client, which keeps its first name. Copy the name from the message into `client-package.json`.

## Which errors point to an old SDK?

`app/invalid_app_object`, in small letters, comes from `zcatalyst-sdk-node`: `initialize` did not get the request or context object. In the new packages, the same mistake gives `app/APP_ERROR`. The old package is [deprecated since 1 October 2026](https://docs.catalyst.zoho.com/en/announcements/2026/js-sdk-launch/).

If a new package lacks a method, look at its version. On Node 20, npm installs 0.0.x without a warning, because 1.x needs Node 22.

## When should I use something else than this page?

- Your message is not here. Search the [official FAQ](https://docs.catalyst.zoho.com/en/faq/).
- The message names a limit. Read [how to raise a default](https://github.com/srinathpasupathi/catalyst-examples/blob/main/limits.md) and send support the exact text.
- There is a status 500 without a useful message. Look at the application logs under **DevOps > Logs**. Log only `code` and `message` of an SDK error, never the whole object.

## Tested examples

- [catalyst-crud-quickstart](https://github.com/srinathpasupathi/catalyst-crud-quickstart): Data Store errors turned into clear answers
- [catalyst-react-starter](https://github.com/srinathpasupathi/catalyst-react-starter): Slate builds and CORS
- [catalyst-python-function-starter](https://github.com/srinathpasupathi/catalyst-python-function-starter): a Python function that always reads the body
- [catalyst-discord-bot](https://github.com/srinathpasupathi/catalyst-discord-bot): short job names

Related guides: [Move to the new SDK](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/migrate-from-zcatalyst-sdk-node.md), [ZCQL](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/zcql-cheat-sheet.md), [Local tests](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-test-catalyst-code-locally.md)

Messages and links checked on 25 December 2026.
