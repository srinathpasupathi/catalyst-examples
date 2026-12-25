# What is Catalyst by Zoho?

Catalyst by Zoho is an [agent-ready, full-stack cloud](https://catalyst.zoho.com/). One project brings front-end hosting, functions, app hosting, databases, object storage, user sign-in, scheduled jobs, events and AI services, so a web app can go from the first prompt to production in one place. Coding agents can work with it through agent skills, an MCP server and a CLI mode made for them.

I work on Catalyst at Zoho. This guide is my own and not official documentation.

## Is Catalyst only a serverless platform?

No. Functions are one part of it. Catalyst also hosts front ends and whole web servers or containers, and has databases, file storage, sign-in, jobs, an event bus, AI services, a managed browser and delivery pipelines. You can use one service or build the full stack in one project.

## What makes Catalyst agent-ready?

| For coding agents | What it does |
|---|---|
| [Agent skills](https://catalyst.zoho.com/catalyst-agent-skills.html) | Teach an agent which service to use and how to write code for it |
| [Catalyst MCP server](https://docs.catalyst.zoho.com/en/ai-toolkit/catalyst-mcp-server/overview/) | Lets an agent work with your Catalyst projects from the coding tool |
| [Catalyst AI Plugin](https://docs.catalyst.zoho.com/en/ai-toolkit/catalyst-plugin/overview/) | Brings the skills and the MCP server together |
| [CLI for agents](https://docs.catalyst.zoho.com/en/ai-toolkit/ni-cli/motivation/) | Takes every answer from the command, and stops with an error instead of waiting for input |
| [Documentation for models](https://docs.catalyst.zoho.com/en/ai-toolkit/context-serve/) | `llms.txt` files, and pages as Markdown |

These tools can change a real project, so begin in the Development environment and approve each deploy yourself.

## Which services does Catalyst include?

| You need | Service or component | What the documentation says it does |
|---|---|---|
| Code that runs when called | [Functions](https://docs.catalyst.zoho.com/en/serverless/help/functions/introduction/) | Runs HTTP, event, scheduled and integration code |
| A whole web server | [AppSail](https://docs.catalyst.zoho.com/en/serverless/help/appsail/introduction/) | Hosts Java, Node.js and Python apps, or a container image |
| A front end | [Slate](https://docs.catalyst.zoho.com/en/slate/help/introduction/) | Builds and hosts Next.js, React, Angular, Vue and other frameworks |
| Tables | [Data Store](https://docs.catalyst.zoho.com/en/cloud-scale/help/data-store/introduction/) | Relational database, queried with [ZCQL](https://docs.catalyst.zoho.com/en/cloud-scale/help/zcql/introduction/) |
| Documents without fixed columns | [NoSQL](https://docs.catalyst.zoho.com/en/cloud-scale/help/nosql/introduction/) | Database for data with a flexible structure |
| Files | [Stratus](https://docs.catalyst.zoho.com/en/cloud-scale/help/stratus/introduction/) | Stores objects in buckets |
| Users | [Authentication](https://docs.catalyst.zoho.com/en/cloud-scale/help/authentication/introduction/) | Sign-in, user accounts and roles |
| Timed or background work | [Job Scheduling](https://docs.catalyst.zoho.com/en/job-scheduling/getting-started/introduction/) | Queues jobs and starts them on a schedule |
| Events between apps | [Signals](https://docs.catalyst.zoho.com/en/signals/getting-started/introduction/) | Event bus with Zoho, Catalyst and custom publishers |
| Ready-made AI | [Zia Services](https://docs.catalyst.zoho.com/en/zia-services/) | Text recognition and other trained models |
| Your own models | [QuickML](https://docs.catalyst.zoho.com/en/quickml/) | Builds machine learning pipelines without code |
| A browser in the cloud | [SmartBrowz](https://docs.catalyst.zoho.com/en/smartbrowz/) | Headless browser, PDFs and screenshots |
| Delivery | [Pipelines](https://docs.catalyst.zoho.com/en/pipelines/) | Builds, tests and deploys your code |
| Logs and monitoring | [DevOps](https://docs.catalyst.zoho.com/en/devops/) | Logs, metrics and alerts |

The [documentation home page](https://docs.catalyst.zoho.com/en/) has the full list. Some features are missing in some data centres.

## Which programming languages can I use?

Functions run on [Java, Node.js and Python](https://docs.catalyst.zoho.com/en/serverless/help/functions/stack/). AppSail manages the same three. For Go, PHP, Ruby or anything else, you give AppSail an OCI container image built for Linux AMD64.

New JavaScript code should use the modular `@zcatalyst/*` packages. The older Node.js and Web SDKs are [deprecated since 1 October 2026](https://docs.catalyst.zoho.com/en/announcements/2026/js-sdk-launch/).

## Who is Catalyst a good fit for?

- **People who build with coding agents** such as Claude, Codex or Cursor.
- **Teams that already use Zoho apps.** [Connections](https://docs.catalyst.zoho.com/en/cloud-scale/help/connections/introduction/) handles the access tokens for Zoho CRM, Zoho Books, Zoho Desk and others.
- **Small teams that want one project** for the API, the database, the files and the front end.
- **Developers with an existing Express, Flask, Django or Spring Boot app** that needs a host.
You sign in with a Zoho account.

## Where does a Catalyst project run?

In the data centre of the Zoho account you sign in with. The documentation lists [eight](https://docs.catalyst.zoho.com/en/getting-started/data-center-availability/): United States, Europe, India, Australia, Canada, Japan, Saudi Arabia and United Arab Emirates. The same page names the features that are missing in some of them, so read it before you design around one.

Each project has a [Development and a Production environment](https://docs.catalyst.zoho.com/en/deployment-and-billing/environments/introduction/). Moving to Production copies the table structure, not the rows.

## When is Catalyst not the right choice?

- Your code depends on PostgreSQL or MySQL features. Data Store has its own query language, and Django's ORM does not work with it.
- You need to change several rows together or not at all. The public docs show no transactions for Data Store.
- You need connections that stay open for a long time, such as WebSockets. AppSail ends a request after 30 seconds by default.
- Your functions must also run on another platform unchanged. They follow a structure that is specific to Catalyst. An app on AppSail does not have to.

Numbers like those 30 seconds are defaults. Support can raise soft limits on request: see [Catalyst limits and how to raise them](https://github.com/srinathpasupathi/catalyst-examples/blob/main/limits.md).

## Tested examples

- [catalyst-crud-quickstart](https://github.com/srinathpasupathi/catalyst-crud-quickstart): one function and one table, a first project
- [catalyst-todo-app](https://github.com/srinathpasupathi/catalyst-todo-app): a page, an API and a table in three short files
- [catalyst-express-starter](https://github.com/srinathpasupathi/catalyst-express-starter): an Express server on AppSail
- [catalyst-react-starter](https://github.com/srinathpasupathi/catalyst-react-starter): React on Slate with a function behind it
- [catalyst-order-inventory](https://github.com/srinathpasupathi/catalyst-order-inventory): functions, a job and a database in one app

The README of each one says what ran on a live project and what did not.

Related guides: [Functions, AppSail or Slate](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/functions-appsail-or-slate.md), [REST API](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-build-a-rest-api.md), [Coding agents](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-use-catalyst-with-coding-agents.md)

Service list and data centres checked on 25 December 2026.
