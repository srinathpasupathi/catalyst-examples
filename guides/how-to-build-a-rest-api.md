# How do I build a REST API on Catalyst by Zoho?

To build a REST API on Catalyst by Zoho, write one Advanced I/O function that handles the routes, and store the data in a Data Store table. Check an API key or a signed-in user first, validate the input, then call the database through the SDK. The Catalyst CLI deploys the function and prints its URL.

I work on Catalyst at Zoho. This guide is my own and not official documentation.

## What do I need before I start?

- Node.js 22 or later, because the `@zcatalyst/*` 1.x packages need it. On Node 20, npm installs an old 0.0.x version without a warning.
- A Catalyst project, and the CLI: `npm install -g zcatalyst-cli`, then `catalyst login`.
- A table in Data Store. The CLI (1.30.0) has no command that adds one, so create it in the console.

An [Advanced I/O function](https://docs.catalyst.zoho.com/en/serverless/help/functions/advanced-io/) receives the native HTTP request and response, so one function can serve many routes. You can also use Express inside it.

## What does the database code look like?

This is shortened from [`functions/products_api/store.js`](https://github.com/srinathpasupathi/catalyst-crud-quickstart/blob/main/functions/products_api/store.js) in catalyst-crud-quickstart:

```js
const { zcAuth } = require('@zcatalyst/auth');
const { Datastore } = require('@zcatalyst/datastore');

// Call this in every request: the SDK reads headers that Catalyst adds to the request.
async function openStore(req) {
  // Admin scope, because callers use our API key and have no Catalyst sign-in.
  const app = await zcAuth.init(req, { scope: 'admin' });
  // Always pass the app to the service class, so calls run with the scope you chose.
  const datastore = new Datastore(app);
  const table = datastore.table(TABLE);

  return {
    create: async (product) => toProduct(await table.insertRow(product).catch(duplicateSku)),
    get: async (id) => found(await table.getRow(id)),
```

The full file also lists, searches, changes and deletes. `TABLE`, `toProduct`, `found` and `duplicateSku` are defined there.

## How do I protect the API?

| Who calls it | What to check |
|---|---|
| Another server | A long random key in a header such as `x-api-key` |
| People who sign in | [Catalyst Authentication](https://docs.catalyst.zoho.com/en/cloud-scale/help/authentication/introduction/), and `scope: 'user'` in the SDK |
| A public web page | Never a key in the page. Everybody can read it there |

Do not send your own key as `Authorization: Bearer` to a function. In a test on 25 December 2026, Catalyst answered 401 before the function ran. Also avoid the variable name `API_KEY`, which is reserved.

Then open the [Scopes and Permissions](https://docs.catalyst.zoho.com/en/cloud-scale/help/data-store/scopes-and-permissions/) of the table and clear the App User role if only the function should reach it.

## How do I deploy and test it?

These commands are from the README of the same example:

```bash
npm run setup
catalyst init --org YOUR_ORG_ID -p YOUR_PROJECT_ID -ni
catalyst deploy --only functions:products_api
```

Routes follow directly after the printed URL, as in `/server/products_api/products`. Test more than the good case: a missing key, a wrong field, a product that does not exist, and the same `sku` twice.

## Which mistakes are common?

- **Reading a list without pages.** A ZCQL query returns 300 rows by default and does not say that there are more. Page with [`LIMIT`](https://docs.catalyst.zoho.com/en/cloud-scale/help/zcql/limit/). Rows count from 1, so the second page of 20 is `LIMIT 21,20`.
- **Searching with `%`.** The wildcard of `LIKE` is [`*`](https://docs.catalyst.zoho.com/en/cloud-scale/help/zcql/where/).
- **Trusting the types.** Numbers come back as text, and a Boolean can be the text `"false"`.
- **Turning a 429 into a 500.** Pass it on, so that the caller tries again.

An Advanced I/O function has 30 seconds by default. The row count and the time are both defaults that you may be able to change: [how limits work](https://github.com/srinathpasupathi/catalyst-examples/blob/main/limits.md).

## When is a function the wrong place for an API?

If you already have an Express, FastAPI or Spring Boot app, deploy it on [AppSail](https://docs.catalyst.zoho.com/en/serverless/help/appsail/introduction/) instead of splitting it into functions. If an endpoint works for minutes, let it start a job and answer at once. If the only consumer is a spreadsheet, a scheduled export is less to look after than an API.

## Tested examples

- [catalyst-crud-quickstart](https://github.com/srinathpasupathi/catalyst-crud-quickstart): create, read, list, update and delete
- [catalyst-api-keys](https://github.com/srinathpasupathi/catalyst-api-keys): API keys with rate limits
- [catalyst-rate-limiter](https://github.com/srinathpasupathi/catalyst-rate-limiter): one file that limits requests per key, user or IP address
- [catalyst-graphql-api](https://github.com/srinathpasupathi/catalyst-graphql-api): GraphQL over two related tables
- [catalyst-fastapi-inventory-api](https://github.com/srinathpasupathi/catalyst-fastapi-inventory-api): the same kind of API in Python on AppSail
- [catalyst-python-function-starter](https://github.com/srinathpasupathi/catalyst-python-function-starter): create, read, list, update and delete in a Python function

Related guides: [Local tests](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-test-catalyst-code-locally.md), [Login and roles](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-add-login-and-roles.md), [Double bookings](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-prevent-double-bookings-and-duplicates.md)

Code and documentation links checked on 25 December 2026.
