# How do I move from zcatalyst-sdk-node to the @zcatalyst packages?

To move a Catalyst by Zoho project from `zcatalyst-sdk-node`, use Node.js 22 or later, install one `@zcatalyst` package for each service, and replace `catalyst.initialize(req)` with `await zcAuth.init(req, { scope })`. Then create each service with `new` and the app. Most method names stay the same. Move one function at a time.

I work on Catalyst at Zoho. This guide is my own and not official documentation.

## By when do I have to move?

The old package has been [deprecated since 1 October 2026](https://docs.catalyst.zoho.com/en/announcements/2026/js-sdk-launch/) and gets security fixes only. Support ends on 1 October 2027. The announcement covers the Web SDK too.

## Which versions do I need?

| | Before | After |
|---|---|---|
| Package | `zcatalyst-sdk-node` 3.4.0 | `@zcatalyst/auth` 1.0.1 and one package for each service |
| Node.js, from `package.json` | 10 or later | 22 or later |
| Types | included | included |

On Node 20, `npm install @zcatalyst/auth` installs 0.0.4 without a warning. Change Node.js first, on your machine and as the `stack` of the function, for example `node24`. Then pin exact versions.

## How does the start of a function change?

Before, from the [migration page](https://docs.catalyst.zoho.com/en/sdk/javascript/v1/migration/):

```js
const catalyst = require('zcatalyst-sdk-node');
const app = catalyst.initialize(req);
```

After, from [`store.js`](https://github.com/srinathpasupathi/catalyst-crud-quickstart/blob/main/functions/products_api/store.js) in catalyst-crud-quickstart:

```js
const { zcAuth } = require('@zcatalyst/auth');
const { Datastore } = require('@zcatalyst/datastore');
```

```js
  const app = await zcAuth.init(req, { scope: 'admin' });
  // Always pass the app to the service class, so calls run with the scope you chose.
  const datastore = new Datastore(app);
```

`initialize` returned the app at once. `init` returns a promise, so the function around it has to be `async`. In job, event and Basic I/O functions, pass [`context`](https://docs.catalyst.zoho.com/en/sdk/javascript/v1/auth-config/node-consideration/) instead of `req`.

## What replaces each call?

| Service | Before | After |
|---|---|---|
| Data Store | `app.datastore().table('Products').insertRow(row)` | `new Datastore(app).table('Products').insertRow(row)` |
| ZCQL | `app.zcql().executeZCQLQuery(query)` | `new Datastore(app).executeZCQLQuery(query)` |
| Stratus | `app.stratus().bucket(name).putObject(key, body)` | `new Stratus(app).bucket(name).putObject(key, body)` |
| Cache | `app.cache().segment().update(key, value, hours)` | `new Cache(app).segment().update(key, value, hours)` |
| Mail | `app.email().sendMail(mail)` | `new Mail(app).sendMail(mail)` |
| Jobs | `app.jobScheduling().job().submitJob(job)` | `new JobScheduling(app).JOB.submitJob(job)` |
| Users | `app.userManagement().getCurrentUser()` | `new UserManagement(app).getCurrentUser()` |

The classes come from `@zcatalyst/datastore`, `stratus`, `cache`, `mail`, `job-scheduling` and, for `UserManagement`, `auth`. The [setup page](https://docs.catalyst.zoho.com/en/sdk/javascript/v1/setup/) lists packages for the other services.

Three details are easy to miss:

- **ZCQL has no package of its own.** It is a method of `Datastore`.
- **Jobs:** the old package has `job()` and, marked as deprecated, `JOB`. The new one only has `JOB`, and `CRON` for schedules.
- **Names:** import `zcAuth` and `Mail`. Some code samples write `ZCAuth` or `Email`, which these versions do not export.

## Which scope should I pass?

Write it down in every function, also if the old code did not:

- `{ scope: 'admin' }` for webhooks, jobs, and public endpoints. Check the caller yourself before that line.
- `{ scope: 'user' }` when the signed-in person's [permissions](https://docs.catalyst.zoho.com/en/sdk/javascript/v1/auth-config/node-consideration/) should decide.

With `user`, `init` fails when nobody is signed in. The code is then `app/AUTH_ERROR` or `app/INVALID_CREDENTIAL`. Turn that into a 401, as [catalyst-expense-approvals](https://github.com/srinathpasupathi/catalyst-expense-approvals/blob/main/functions/expenses_api/lib/store.js) does.

## What is different when the code runs?

| Topic | Before | After |
|---|---|---|
| Codes of errors that the SDK makes | small letters, `app/invalid_app_object` | capitals, `app/INVALID_CREDENTIAL` |
| Result of `deleteRow` | `true` or `false` | nothing, or an error |
| Result of `putObject` | `true` or `false` | nothing, or an error |
| Bucket name | not checked in `bucket()` | `bucket()` refuses characters other than letters, digits and hyphens |

Search your code for `if (await table.deleteRow(id))`. After the move, that condition is never true, although the row is gone.

These things stay the same:

- Errors from the server are plain objects with `statusCode`, `code` and `message`. They are not instances of `Error`, so `err instanceof Error` is false. Log chosen fields only, never the whole error.
- Codes such as `DUPLICATE_VALUE` keep their spelling.
- Both packages can send a request again after a broken connection. Protect inserts with a unique column.
- Integer columns come back as text, and ZCQL rows are wrapped in the table name.

## In which order should I work?

1. Search for `zcatalyst-sdk-node` and list the services that each function uses.
2. Write a small test for each function while it still runs on the old package.
3. Change Node.js and the `stack`.
4. Install the new packages next to the old one. Both load in the same process.
5. Move one function: imports, `await`, scope, services, then conditions on return values and error codes.
6. Deploy it to Development, and try one success, one refused call and one signed-out call.
7. Remove the old package when no file needs it.

File Store needs a decision. `app.filestore()` has no 1.x package on npm: `@zcatalyst/filestore` is at 0.0.2. For new uploads, look at [Stratus](https://docs.catalyst.zoho.com/en/cloud-scale/help/stratus/introduction/). Existing files do not move by themselves.

## What can I tell a coding agent?

```text
Move functions/<name> from zcatalyst-sdk-node to the modular @zcatalyst packages.
- Node.js 22 or later. Install exact 1.x versions. Stop if npm gives you 0.0.x.
- Start with: const app = await zcAuth.init(req, { scope: 'admin' or 'user' }).
  Use context instead of req in job, event and Basic I/O functions.
- Create services with new and always pass app. ZCQL is Datastore.executeZCQLQuery.
- Jobs: use .JOB.submitJob, not .job().
- deleteRow and putObject return nothing now. Find code that uses their result.
- SDK error codes such as app/... are in capitals now.
- Read the .d.ts files in node_modules/@zcatalyst before you use a method.
- Do not change behaviour, table names or answers. Run the tests, then show the diff.
```

## When is it better to wait or to choose something else?

- The function is about to be retired. Leave it on the old package until then, but before October 2027.
- The code is Java or Python. Those SDKs are separate.
- You only want a newer Node.js. The old package still loads on Node 24, so you can do these two steps at different times.

A move of the SDK does not change [the limits of your project](https://github.com/srinathpasupathi/catalyst-examples/blob/main/limits.md).

## What was run, and what was only read?

The new calls run in the published examples that this page links to. Both packages were also loaded side by side on Node 24, to compare how they start and which methods exist. The old calls come from the [old documentation](https://docs.catalyst.zoho.com/en/sdk/nodejs/v2/cloud-scale/data-store/insert-rows/) and the source of 3.4.0. They were not run against a Catalyst project for this page. The table of differences comes from the source of both.

## Tested examples

- [catalyst-crud-quickstart](https://github.com/srinathpasupathi/catalyst-crud-quickstart): Data Store and ZCQL
- [catalyst-scheduled-reports](https://github.com/srinathpasupathi/catalyst-scheduled-reports): Mail in a job function
- [catalyst-screenshot-api](https://github.com/srinathpasupathi/catalyst-screenshot-api): Stratus and Cache
- [catalyst-spreadsheet-export](https://github.com/srinathpasupathi/catalyst-spreadsheet-export): jobs that a function submits

Related guides: [Error messages](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/catalyst-error-messages.md), [Coding agents](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-use-catalyst-with-coding-agents.md), [Local tests](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-test-catalyst-code-locally.md)

Package versions checked on 25 December 2026.
