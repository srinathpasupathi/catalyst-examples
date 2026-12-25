# How do I deploy a Next.js or React app on Catalyst by Zoho?

Deploy Next.js and React apps on Catalyst by Zoho with Slate, its front-end hosting service. Slate builds the project from a Git repository, an upload or the Catalyst CLI, and gives it an HTTPS address. Put database code in a Catalyst function, which a Next.js server or a React page then calls over HTTP.

I work on Catalyst at Zoho. This guide is my own and not official documentation.

## What does Slate support?

The [Slate introduction](https://docs.catalyst.zoho.com/en/slate/help/introduction/) names native support for Next.js, React, Vite, Angular, Astro, Vue, Svelte, Nuxt and others. It also describes custom domains, SSL certificates and a [preview address for each deployment](https://docs.catalyst.zoho.com/en/slate/help/deployment-previews/).

| | Next.js | React with Vite |
|---|---|---|
| `framework` setting | `nextjs` | `react-vite` |
| Build folder | `.next` | `dist` |
| Code on the server | Yes. A rendered page and a route handler worked in the live test | No |
| Secrets | In Slate variables, read on the server | Never. The browser gets all of the code |
| Memory setting | [128 to 2048 MB, 256 by default](https://docs.catalyst.zoho.com/en/slate/help/memory/) | Not used |

## What does the configuration look like?

This is [`web/.catalyst/slate-config.toml`](https://github.com/srinathpasupathi/catalyst-nextjs-starter/blob/main/web/.catalyst/slate-config.toml) from catalyst-nextjs-starter:

```toml
# Read on the first deploy of the app. After that, change these in the Catalyst console.
framework = "nextjs"
install_command = "npm ci"
build_command = "npm run build"
build_path = ".next"
deployment_name = "default"
root_path = "./"
```

Deploy with `catalyst deploy slate YOUR_APP_NAME`. This form waits for the build and shows its log. `catalyst deploy --only slate:YOUR_APP_NAME` returns without waiting. Read the last lines in both cases: the first form ended with exit code 0 even after a failed build.

## Why does my React page get a CORS error?

Slate and functions have different host names, so the browser treats the call as cross-origin. Add the host name of the web app under [Authorized Domains](https://docs.catalyst.zoho.com/en/cloud-scale/help/authentication/whitelisting/authorized-domains/implementation/) and switch on CORS there. Do not add the header in the function too, because browsers refuse an answer that has it twice.

The React starter explains this step, but the call across the two addresses was not tested live. A Next.js route handler avoids the question: the browser talks only to Next.js, and Next.js calls the function.

## Which Next.js version works?

On 25 December 2026, Next.js 16.4.6 built on Slate and 16.5.3 did not. Pin the version, and deploy an update to Development before you rely on it. That is one measurement on one day, so a later version can work.

## What else should I know?

- Set [environment variables](https://docs.catalyst.zoho.com/en/slate/help/environment-variables/) in the console and deploy again. The running app does not see them before that.
- A name that starts with `NEXT_PUBLIC_` or `VITE_` ends up in the public JavaScript.
- The CLI uploads `.env` files with the source. Keep secrets out of that folder.
- Reloading an address such as `/tips/123` worked for the Vite app without a redirect rule.
- Slate replaced the body of 500, 502, 503 and 504 answers with its own page. Check for JSON before you parse an error.

The number of apps in a project has a default too. You can [ask for more](https://github.com/srinathpasupathi/catalyst-examples/blob/main/limits.md).

## When should I not use Slate?

- An Express or Spring Boot server that also serves the front end belongs on [AppSail](https://docs.catalyst.zoho.com/en/serverless/help/appsail/introduction/). Then there is one address and no CORS.
- A few plain HTML files next to your functions can use [web client hosting](https://docs.catalyst.zoho.com/en/cloud-scale/help/web-client-hosting/introduction/), without a build.
- If your app depends on Server Actions, ISR or image optimization, test those first. The starter does not use them, and the Slate pages linked here do not describe them.

## Tested examples

- [catalyst-nextjs-starter](https://github.com/srinathpasupathi/catalyst-nextjs-starter): a guestbook with a rendered page, a route handler and a database
- [catalyst-react-starter](https://github.com/srinathpasupathi/catalyst-react-starter): React, Vite and React Router with a function as the API
- [catalyst-saas-starter](https://github.com/srinathpasupathi/catalyst-saas-starter): React with workspaces and roles. Its sign-in was not tested live

Related guides: [Functions, AppSail or Slate](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/functions-appsail-or-slate.md), [REST API](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-build-a-rest-api.md), [Login and roles](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-add-login-and-roles.md)

Slate pages and both configurations checked on 25 December 2026.
