# Should I use Functions, AppSail or Slate on Catalyst by Zoho?

On Catalyst by Zoho, use Functions for small APIs, webhooks and jobs, AppSail for a complete web server such as Express, Django or Spring Boot, and Slate for a front end such as Next.js or React. They work together in one project. A common setup is Slate for the pages and one function for the data.

I work on Catalyst at Zoho. This guide is my own and not official documentation.

## How do the three compare?

| | [Functions](https://docs.catalyst.zoho.com/en/serverless/help/functions/introduction/) | [AppSail](https://docs.catalyst.zoho.com/en/serverless/help/appsail/introduction/) | [Slate](https://docs.catalyst.zoho.com/en/slate/help/introduction/) |
|---|---|---|---|
| Made for | Backend logic, events, schedules | Independent web services | Front-end apps |
| Languages | Java, Node.js, Python | The same, or any language in a container image | JavaScript frameworks |
| Code structure | A handler that Catalyst defines | Your own server, listening on a port | The framework's own |
| Starts from a schedule | Yes, as a job function | Yes, as the target of a job | No page describes it |
| Time for one request | [30 seconds](https://docs.catalyst.zoho.com/en/serverless/help/functions/advanced-io/) by default, for Advanced I/O | [30 seconds](https://docs.catalyst.zoho.com/en/serverless/help/appsail/appsail-basics/) by default | Not stated on the linked page |
| Packages | Node.js: uploaded with the function. Python: installed by the CLI from `requirements.txt` during the deploy | Uploaded with the app | Installed during the build |
| What you are billed for | [Execution time, by memory size](https://docs.catalyst.zoho.com/en/faq/billing/estimate-monthly-cost/) | [Time that instances run, by memory size](https://docs.catalyst.zoho.com/en/faq/billing/estimate-monthly-cost/) | Not stated on the pages that are linked here |

A default is a starting value. [This page](https://github.com/srinathpasupathi/catalyst-examples/blob/main/limits.md) explains how to ask for a higher one.

## Which one fits my project?

| You have or want | Start with |
|---|---|
| A few endpoints and a table | An Advanced I/O function |
| Something that receives webhooks | An Advanced I/O function |
| Nightly or slow work | A [job function](https://docs.catalyst.zoho.com/en/serverless/help/functions/job-functions/) |
| A reaction to an event in Data Store or a Zoho app | An [event function](https://docs.catalyst.zoho.com/en/serverless/help/functions/event-functions/) with Signals |
| An existing Express, Flask, Django, FastAPI or Spring Boot app | AppSail |
| An app in Go, PHP or Ruby | AppSail with a container image |
| A remote MCP server | AppSail |
| Next.js, or React built with Vite | Slate |
| Plain HTML files for a small tool | [Web client hosting](https://docs.catalyst.zoho.com/en/cloud-scale/help/web-client-hosting/introduction/), or Slate |

## Can I combine them?

Yes. Remember two things:

- Each has its own address. A page on Slate that calls a function crosses from one host name to another, so the browser asks for [CORS](https://docs.catalyst.zoho.com/en/cloud-scale/help/authentication/whitelisting/authorized-domains/implementation/).
- Functions and AppSail apps in a project can share Data Store tables and Stratus buckets. Let one of them own the rules for a table, or the checks drift apart.

## What are the signs that I chose the wrong one?

- **Function:** you rebuild middleware, sessions and templates by hand. Move to AppSail.
- **Function:** requests come close to the time limit. Start a job and answer at once.
- **AppSail:** the app has two routes and is called a few times a day. A function needs less care.
- **AppSail:** you keep data in memory and it disappears. Instances stop when they are idle, so use Data Store.
- **Slate:** the browser code holds a secret key. Move that call into a function.

## Does the Catalyst SDK work in all of them?

In functions and in AppSail with a managed runtime, yes. In a container image on AppSail, [the documentation says no](https://docs.catalyst.zoho.com/en/serverless/help/appsail/implement-catalyst-sdk/). For a Next.js server on Slate, the linked pages do not promise it. The tested example therefore calls a function with a secret key.

## When does none of the three fit?

- The program needs a graphics card, a fixed machine or its own network. Use a virtual server.
- It has to hold connections open for hours, as a game server does.
- You only need a form, an approval and a report for a small team. A low-code tool such as Zoho Creator can be enough.

## Tested examples

- Functions: [catalyst-crud-quickstart](https://github.com/srinathpasupathi/catalyst-crud-quickstart), [catalyst-cron-heartbeat](https://github.com/srinathpasupathi/catalyst-cron-heartbeat)
- AppSail: [catalyst-express-starter](https://github.com/srinathpasupathi/catalyst-express-starter), [catalyst-spring-boot-starter](https://github.com/srinathpasupathi/catalyst-spring-boot-starter), [catalyst-flask-starter](https://github.com/srinathpasupathi/catalyst-flask-starter)
- Slate with a function: [catalyst-nextjs-starter](https://github.com/srinathpasupathi/catalyst-nextjs-starter), [catalyst-react-starter](https://github.com/srinathpasupathi/catalyst-react-starter)

Related guides: [Python apps](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-deploy-python-apps.md), [Next.js and React](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-deploy-nextjs-and-react.md), [Scheduled jobs](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-run-scheduled-and-background-jobs.md)

Comparison checked against the linked pages on 25 December 2026.
