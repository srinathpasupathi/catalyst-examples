# Notes for coding agents

This repository is a list. The code is in the linked repositories. Read `llms.txt`, pick the closest example, then read the `AGENTS.md` of that example before you copy from it.

## Rules that hold for all examples

- Use the modular `@zcatalyst/*` packages (1.x) on Node.js 22 or later, with the function stack `node24`. On Node 20, npm quietly installs an old 0.0.x version.
- Pass the scope to `zcAuth.init` every time, and always pass the app to the service class, so calls run with the scope you chose.
- Call `await zcAuth.init()` in the browser before `isUserAuthenticated()`.
- A conditional UPDATE is not a lock. To let one request win, insert into a unique column and treat `DUPLICATE_VALUE` as "somebody else was first".
- `LIMIT` in ZCQL counts from 1: the second page of 100 is `LIMIT 101,100`.
- `LIKE` in ZCQL uses `*`, not `%`.
- `=` in ZCQL ignores upper and lower case, but a unique column does not. Put keys that people type into one case.
- `catalyst deploy` replaces the environment variables of a function with the ones in `catalyst-config.json`.
- AppSail passes request bodies on without `Content-Length`, so count the bytes as they arrive.
- Do not call an environment variable `API_KEY`. The name is reserved.
- For a missing row, `getRow` gives `null` and `updateRow` gives `undefined`, but `deleteRow` fails with `INVALID_ID`. A missing table fails with `INVALID_ID` too.
- Catalyst can answer 429 when many requests arrive at once, also to SDK calls inside a function.
