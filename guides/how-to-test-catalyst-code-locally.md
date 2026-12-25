# How do I test Catalyst by Zoho code on my own computer?

Use `catalyst serve` to run functions and web apps of a Catalyst by Zoho project on localhost, and the functions shell for types that have no URL. For automated tests, start your handler in a small HTTP server and point the SDK to a fake Data Store. Then repeat the important cases on a real deployment.

I work on Catalyst at Zoho. This guide is my own and not official documentation.

## Which command runs what?

| You want to run | Tool |
|---|---|
| Basic I/O, Advanced I/O and Browser Logic functions, AppSail apps, web clients | [`catalyst serve`](https://docs.catalyst.zoho.com/en/cli/v1/serve-resources/introduction/) |
| A Slate app | [`catalyst serve --only slate`](https://docs.catalyst.zoho.com/en/cli/v1/serve-resources/serve-all-resources/), with a start command in its configuration |
| Basic I/O, Cron, Event and Integration functions | [`functions:shell`](https://docs.catalyst.zoho.com/en/cli/v1/working-with-functions/functions-shell/) |
| Rules and calculations | `node --test` or `pytest`, without Catalyst |
| Everything with one command and no account | The approach below |

Work in the Development environment while you try things, so that a mistake does not touch real data.

## How do I write a test without a Catalyst account?

The example tests use the real SDK packages and replace only the server behind them. From [`test/api.test.js`](https://github.com/srinathpasupathi/catalyst-crud-quickstart/blob/main/test/api.test.js) in catalyst-crud-quickstart:

```js
test('creates, reads, updates and deletes a product', async () => {
  const created = await call('POST', '/products', MUG);
  assert.equal(created.status, 201);
  const { id, ...product } = created.body;
  // Real types, although Data Store answers with text. "false" would be true in JavaScript.
  assert.deepEqual(product, { sku: 'MUG-1', title: "O'Brien mug", price_cents: 1250, in_stock: false });
```

The fake is one file, `test/fake-datastore.js`, with about 110 lines. It starts a server on `127.0.0.1` that keeps rows in memory. To run all of it:

```bash
npm run setup
npm test
```

No login, key or internet connection is needed for the test run itself. That also makes it suitable for a build server and for coding agents.

## What must the fake copy?

A friendly fake hides mistakes. Let yours behave like the measured service:

- numbers come back as text;
- a unique column refuses the second row with `DUPLICATE_VALUE`;
- a query returns 300 rows by default, even if there are more;
- row IDs are longer than a JavaScript number can hold exactly;
- a missing row gives `null` for a read, but an error for a delete.

If you learn something new from the live service, change the fake first and then the code.

## Which cases are worth a test?

1. No key, a wrong key, and a person without the right role.
2. A missing field, a wrong type, a very long text, an apostrophe in a name.
3. The same request twice, and twenty at once.
4. An answer that gets lost after the row was saved.
5. A database that does not answer. The caller should get a clear error, and the log should hold no secret.

Break the code on purpose once, for example by removing the key check. If all tests still pass, they do not test it.

## What can only a live test show?

- Whether packages for Linux were uploaded, and whether the app starts there
- Table settings, such as Is Unique and the permissions of App User
- What happens to headers, addresses and bodies on the way to your code
- Real sign-ins, emails and connections
- Time limits, and many requests together

The CRUD example has its live results in a file called RESULTS.md. Keep one like it: the date, the environment, the command and the answer. A default that you meet there may be adjustable, as [this page](https://github.com/srinathpasupathi/catalyst-examples/blob/main/limits.md) describes.

## When is a local setup not worth it?

For a first try with one function, deploy it to Development and call it with curl. That takes minutes, and shows the real behaviour. Fakes pay off when several people change the code, or when a mistake would cost money. For the look of a page, a browser says more than any test.

## Tested examples

- [catalyst-crud-quickstart](https://github.com/srinathpasupathi/catalyst-crud-quickstart): the test setup above
- [catalyst-expense-approvals](https://github.com/srinathpasupathi/catalyst-expense-approvals): `npm run dev` with a fake sign-in in the browser
- [catalyst-csv-import-python](https://github.com/srinathpasupathi/catalyst-csv-import-python): `pytest`, with a run stopped before and after each call
- [catalyst-time-tracker](https://github.com/srinathpasupathi/catalyst-time-tracker): `npm run race`, a check for your own deployment

Related guides: [REST API](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-build-a-rest-api.md), [Coding agents](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-use-catalyst-with-coding-agents.md)

CLI pages and test files checked on 25 December 2026.
