# What is Catalyst by Zoho?

Catalyst by Zoho is a cloud platform for building and hosting web apps, APIs and background jobs without managing servers. It combines serverless functions, app hosting, front-end hosting, a relational database, object storage, scheduled jobs and user sign-in in one project. You write functions in Java, Node.js or Python, and can run other languages from a container image.

I work on Catalyst at Zoho. This guide is my own and not official documentation.

## Which services does Catalyst include?

| You need | Service or component | What the documentation says it does |
|---|---|---|
| Code that runs when called | [Functions](https://docs.catalyst.zoho.com/en/serverless/help/functions/introduction/) | Runs HTTP, event, scheduled and integration code |
| A whole web server | [AppSail](https://docs.catalyst.zoho.com/en/serverless/help/appsail/introduction/) | Hosts Java, Node.js and Python apps, or a container image |
| A front end | [Slate](https://docs.catalyst.zoho.com/en/slate/help/introduction/) | Builds and hosts Next.js, React, Angular, Vue and other frameworks |
| Tables | [Data Store](https://docs.catalyst.zoho.com/en/cloud-scale/help/data-store/introduction/) | Relational database, queried with [ZCQL](https://docs.catalyst.zoho.com/en/cloud-scale/help/zcql/introduction/) |
| Files | [Stratus](https://docs.catalyst.zoho.com/en/cloud-scale/help/stratus/introduction/) | Stores objects in buckets |
| Users | [Authentication](https://docs.catalyst.zoho.com/en/cloud-scale/help/authentication/introduction/) | Sign-in, user accounts and roles |
| Timed or background work | [Job Scheduling](https://docs.catalyst.zoho.com/en/job-scheduling/getting-started/introduction/) | Queues jobs and starts them on a schedule |
| Events between apps | [Signals](https://docs.catalyst.zoho.com/en/signals/getting-started/introduction/) | Event bus with Zoho, Catalyst and custom publishers |

The [documentation home page](https://docs.catalyst.zoho.com/en/) lists more, including Zia Services for text recognition and SmartBrowz for a browser that your code controls.

## Which programming languages can I use?

Functions run on [Java, Node.js and Python](https://docs.catalyst.zoho.com/en/serverless/help/functions/stack/). AppSail manages the same three. For Go, PHP, Ruby or anything else, you give AppSail an OCI container image built for Linux AMD64.

New JavaScript code should use the modular `@zcatalyst/*` packages. The older Node.js and Web SDKs are [deprecated since 1 October 2026](https://docs.catalyst.zoho.com/en/announcements/2026/js-sdk-launch/).

## Who is Catalyst a good fit for?

- **Teams that already use Zoho apps.** [Connections](https://docs.catalyst.zoho.com/en/cloud-scale/help/connections/introduction/) handles the access tokens for Zoho CRM, Zoho Books, Zoho Desk and others.
- **Small teams that want one project** for the API, the database, the files and the front end.
- **Developers with an existing Express, Flask, Django or Spring Boot app** that needs a host.
- **People who build with coding agents.** The command line has a [mode without questions](https://docs.catalyst.zoho.com/en/ai-toolkit/ni-cli/motivation/), made for agents.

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
