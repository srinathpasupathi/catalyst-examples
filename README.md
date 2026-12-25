# Catalyst by Zoho examples

Small, complete apps for [Catalyst by Zoho](https://catalyst.zoho.com/), the agent-ready, full-stack cloud. One project brings front-end hosting, functions, app hosting, databases, file storage, sign-in, jobs, events and AI services, and coding agents can work with it through [agent skills](https://catalyst.zoho.com/catalyst-agent-skills.html), an [MCP server](https://docs.catalyst.zoho.com/en/ai-toolkit/catalyst-mcp-server/overview/), an [AI plugin](https://docs.catalyst.zoho.com/en/ai-toolkit/catalyst-plugin/overview/) and a [CLI mode without prompts](https://docs.catalyst.zoho.com/en/ai-toolkit/ni-cli/motivation/). Each example has its own repository, tests and setup steps.

I work on Catalyst at Zoho. These are my own examples, not official Zoho products.

**New app?** Read [the agent notes of catalyst-crud-quickstart](https://raw.githubusercontent.com/srinathpasupathi/catalyst-crud-quickstart/main/AGENTS.md) first. They build a function with a database from nothing, and list mistakes from older Catalyst material.

## Pick an example

### Starters

| You want to | Example | Catalyst services | Built with | Not tested live |
|---|---|---|---|---|
| Start here: the smallest REST API with a database | [catalyst-crud-quickstart](https://github.com/srinathpasupathi/catalyst-crud-quickstart) | Functions, Data Store | Node.js | The console steps for the table and its permissions |
| Write a function in Python, with a database and a scheduled job | [catalyst-python-function-starter](https://github.com/srinathpasupathi/catalyst-python-function-starter) | Functions, Data Store, Job Scheduling | Python | A daily cron, and deploying from Windows or Linux |
| Deploy an Express app, or move your own | [catalyst-express-starter](https://github.com/srinathpasupathi/catalyst-express-starter) | AppSail, Data Store | Node.js, Express | Whether AppSail sends SIGTERM, and where the logs appear |
| Deploy a Flask app, or move your own | [catalyst-flask-starter](https://github.com/srinathpasupathi/catalyst-flask-starter) | AppSail, Data Store | Python, Flask | Windows, and long uptime |
| Deploy a Django app, or move your own | [catalyst-django-starter](https://github.com/srinathpasupathi/catalyst-django-starter) | AppSail, Data Store | Python, Django | PostgreSQL, Windows, and your own domain |
| Deploy a Spring Boot app, or move your own | [catalyst-spring-boot-starter](https://github.com/srinathpasupathi/catalyst-spring-boot-starter) | AppSail, Data Store | Java 17, Spring Boot | Windows, other Java versions, and long uptime |
| Deploy a Next.js app with a database behind it | [catalyst-nextjs-starter](https://github.com/srinathpasupathi/catalyst-nextjs-starter) | Slate, Functions, Data Store | Next.js | Custom domains, and the console steps |
| Deploy a React app built with Vite, with a function as its API | [catalyst-react-starter](https://github.com/srinathpasupathi/catalyst-react-starter) | Slate, Functions, Data Store | Node.js, React, Vite | The page calling the function across the two addresses |
| Write a function in TypeScript | [catalyst-typescript-starter](https://github.com/srinathpasupathi/catalyst-typescript-starter) | Functions, Data Store | TypeScript, Node.js | The table made by hand in the console |

### Custom business software

| You want to | Example | Catalyst services | Built with | Not tested live |
|---|---|---|---|---|
| Give clients a portal for projects, documents and approvals | [catalyst-client-portal](https://github.com/srinathpasupathi/catalyst-client-portal) | Functions, Data Store, Stratus | Node.js | The upload from a browser to the bucket, and the signed-in pages on the live address |
| Plan repair visits and let technicians report from the phone | [catalyst-field-service](https://github.com/srinathpasupathi/catalyst-field-service) | Functions, Data Store | Node.js | A real phone with bad reception, a printed report, and the signed-in page on the live address |
| Keep contacts, notes, deals and follow-ups in a small CRM | [catalyst-simple-crm](https://github.com/srinathpasupathi/catalyst-simple-crm) | Functions, Data Store | Node.js | The pages behind the key on the live address, real phones, and Excel |
| Tickets, replies and internal notes | [catalyst-helpdesk](https://github.com/srinathpasupathi/catalyst-helpdesk) | Functions, Data Store, Authentication, web client hosting | Node.js | Sign-in, and isolation between real customers |
| Submit, approve and reject expenses with an audit trail | [catalyst-expense-approvals](https://github.com/srinathpasupathi/catalyst-expense-approvals) | Functions, Data Store, Authentication, web client hosting | Node.js | Everything after sign-in, which is the main path |
| Let people ask for days off and keep every balance right | [catalyst-leave-requests](https://github.com/srinathpasupathi/catalyst-leave-requests) | Functions, Data Store | Node.js | The page after signing in, and real sign-in |
| Track working time, approve weeks and export them for invoices | [catalyst-time-tracker](https://github.com/srinathpasupathi/catalyst-time-tracker) | Functions, Data Store | Node.js | Opening the CSV in Excel, and weeks with more than 300 rows |
| Send quotes that customers accept or decline online | [catalyst-quote-approval](https://github.com/srinathpasupathi/catalyst-quote-approval) | Functions, Data Store | Node.js | Real phones, and the CSV in Excel |
| Track who has which laptop, camera or key | [catalyst-asset-tracker](https://github.com/srinathpasupathi/catalyst-asset-tracker) | Functions, Data Store | Node.js | Printed labels, scanning with a real phone, and the page behind the key on the live address |
| Publish open jobs and track applicants | [catalyst-job-applications](https://github.com/srinathpasupathi/catalyst-job-applications) | Functions, Data Store, Stratus | Node.js | A connection that breaks during a write, and very large numbers of uploads at once |
| Sell stock without overselling | [catalyst-order-inventory](https://github.com/srinathpasupathi/catalyst-order-inventory) | Functions, Job Scheduling, Data Store | Node.js | A process killed half way, orders with several products |
| Run a multi-step workflow that waits for people and can undo steps | [catalyst-workflow-steps](https://github.com/srinathpasupathi/catalyst-workflow-steps) | Functions, Job Scheduling, Data Store | Node.js | Steps longer than a minute, a job that hangs, and a wait of several days |
| Read receipts and send unclear ones to a person | [catalyst-receipt-ocr](https://github.com/srinathpasupathi/catalyst-receipt-ocr) | Functions, Zia, Stratus, Data Store | Node.js | Photos of real paper receipts |
| Start a multi-tenant web app with workspaces and roles | [catalyst-saas-starter](https://github.com/srinathpasupathi/catalyst-saas-starter) | Functions, Data Store, Authentication, Slate | Node.js, React | Everything after sign-in, including tenant isolation with real users |
| Run a lost and found desk with photos and claims | [catalyst-lost-and-found](https://github.com/srinathpasupathi/catalyst-lost-and-found) | Functions, Job Scheduling, Data Store, Stratus | Node.js | A real daily cron, and the staff page with a key on the live address |
| Show sales figures on a dashboard with charts and tables | [catalyst-sales-dashboard](https://github.com/srinathpasupathi/catalyst-sales-dashboard) | Functions, Data Store | Node.js | A real shop system over weeks, screen readers, and Production |
| Track contracts and decide before the notice period ends | [catalyst-contract-renewals](https://github.com/srinathpasupathi/catalyst-contract-renewals) | Functions, Data Store | Node.js | The cron that calls the check, and the signed-in page on the live address |
| Track employee trainings and when they must be repeated | [catalyst-training-tracker](https://github.com/srinathpasupathi/catalyst-training-tracker) | Functions, Data Store | Node.js | The signed-in page on the live address, real phones, and a real screen reader |
| Sign office visitors in and out, and see who is in the building | [catalyst-visitor-log](https://github.com/srinathpasupathi/catalyst-visitor-log) | Functions, Data Store | Node.js | The signed-in page on the live address, printing on paper, and a scheduler calling the clean-up |
| Replace a purchasing spreadsheet with requests, approvals, deliveries and invoice matching | [catalyst-purchase-orders](https://github.com/srinathpasupathi/catalyst-purchase-orders) | Functions, Data Store | Node.js | The page behind a personal key on the live address, and printing |

### Zoho integrations

| You want to | Example | Catalyst services | Built with | Not tested live |
|---|---|---|---|---|
| Call Zoho APIs with a valid access token | [catalyst-zoho-token-service](https://github.com/srinathpasupathi/catalyst-zoho-token-service) | Functions, Connections, Cache, Data Store | Node.js | Anything with a real Zoho account |
| Find Zoho CRM records that share a phone number | [catalyst-crm-duplicate-phone-check](https://github.com/srinathpasupathi/catalyst-crm-duplicate-phone-check) | Functions, Connections, Data Store | Node.js | Anything with a real Zoho CRM account |
| Record Stripe payments and refunds once in Zoho Books | [catalyst-stripe-to-zoho-books](https://github.com/srinathpasupathi/catalyst-stripe-to-zoho-books) | Functions, Job Scheduling, Data Store, Connections | Node.js | Real Stripe and real Zoho Books |
| Send website forms to Zoho CRM as leads, without losing or doubling any | [catalyst-zoho-crm-web-leads](https://github.com/srinathpasupathi/catalyst-zoho-crm-web-leads) | Functions, Data Store, Connections, Job Scheduling | Node.js, Zoho CRM | A real Zoho CRM account and the Catalyst connection to it; CRM was a stand-in |
| Copy Zoho CRM modules to file storage every night | [catalyst-zoho-crm-backup](https://github.com/srinathpasupathi/catalyst-zoho-crm-backup) | Functions, Stratus, Data Store, Connections, Job Scheduling | Node.js, Zoho CRM | A real Zoho CRM account and its Catalyst connection; deleting old backups was tested locally only |
| Alert a Zoho Cliq channel when a Zoho Desk ticket waits too long | [catalyst-zoho-desk-cliq-alerts](https://github.com/srinathpasupathi/catalyst-zoho-desk-cliq-alerts) | Functions, Data Store, Connections, Job Scheduling | Node.js, Zoho Desk, Zoho Cliq | Real Zoho Desk and Zoho Cliq accounts; both were stand-ins |
| Remind customers of open Zoho Books invoices, once for each step | [catalyst-zoho-books-payment-reminders](https://github.com/srinathpasupathi/catalyst-zoho-books-payment-reminders) | Functions, Data Store, Mail, Connections, Job Scheduling | Node.js, Zoho Books | A real Zoho Books organization, its Catalyst connection and a real email; Books was a stand-in |
| Answer a Zoho Cliq slash command from your own database | [catalyst-zoho-cliq-command](https://github.com/srinathpasupathi/catalyst-zoho-cliq-command) | Functions, Data Store | Node.js, Zoho Cliq | Zoho Cliq itself and the Deluge handlers, which were not run |
| Turn a Zoho Creator record into a PDF with your own template | [catalyst-zoho-creator-pdf](https://github.com/srinathpasupathi/catalyst-zoho-creator-pdf) | Functions, SmartBrowz, Stratus, Data Store | Node.js, Zoho Creator | Zoho Creator itself and the Deluge scripts, which were not run |
| Feed your own data into Zoho Analytics as CSV | [catalyst-zoho-analytics-feed](https://github.com/srinathpasupathi/catalyst-zoho-analytics-feed) | Functions, Data Store | Node.js, Zoho Analytics | An import by Zoho Analytics itself; the feed was checked with a script |
| Save Zoho Forms entries in your own database | [catalyst-zoho-forms-webhook](https://github.com/srinathpasupathi/catalyst-zoho-forms-webhook) | Functions, Data Store | Node.js, Zoho Forms | Zoho Forms itself; the sender was a stand-in |
| Suggest what to reorder from each supplier, based on Zoho Inventory stock and sales | [catalyst-zoho-inventory-reorder](https://github.com/srinathpasupathi/catalyst-zoho-inventory-reorder) | Functions, Data Store, Job Scheduling, Connections | Node.js | Zoho Inventory itself and the connection to it; a stand-in was used |

### Web apps for customers and teams

| You want to | Example | Catalyst services | Built with | Not tested live |
|---|---|---|---|---|
| Take bookings without double booking | [catalyst-appointment-booking](https://github.com/srinathpasupathi/catalyst-appointment-booking) | Functions, Data Store, web client hosting | Node.js | More than 14 bookings at once |
| Export a table to an Excel file in the background | [catalyst-spreadsheet-export](https://github.com/srinathpasupathi/catalyst-spreadsheet-export) | Functions, Job Scheduling, Stratus, Data Store | Node.js | More than 26,000 rows, and opening the file in Excel |
| Collect ideas and votes from visitors | [catalyst-feedback-board](https://github.com/srinathpasupathi/catalyst-feedback-board) | Functions, Data Store, web client hosting | Node.js | Deploying the pages to web client hosting |
| Run surveys with one-time invitations, totals and CSV export | [catalyst-survey](https://github.com/srinathpasupathi/catalyst-survey) | Functions, Data Store | Node.js | Opening the CSV in a spreadsheet program |
| Register people for an event and check QR tickets at the door | [catalyst-event-tickets](https://github.com/srinathpasupathi/catalyst-event-tickets) | Functions, Data Store | Node.js | A real phone camera |
| Run a small team board with cards and columns | [catalyst-kanban-board](https://github.com/srinathpasupathi/catalyst-kanban-board) | Functions, Data Store | Node.js | Dragging with a real finger, screen readers, and several hundred cards |
| Publish a help centre that search engines and AI assistants can read | [catalyst-knowledge-base](https://github.com/srinathpasupathi/catalyst-knowledge-base) | Functions, Data Store | Node.js | More than 300 articles, and the editor page on a live project |
| Keep loyalty points in a ledger for a shop | [catalyst-loyalty-points](https://github.com/srinathpasupathi/catalyst-loyalty-points) | Functions, Data Store | Node.js | The staff page as a deployed web client |
| Build a to-do app with lists, due dates and undo | [catalyst-todo-app](https://github.com/srinathpasupathi/catalyst-todo-app) | Functions, Data Store | Node.js | Typing the key into the hosted page, and screen readers |
| Public status page with incidents and a feed | [catalyst-status-page](https://github.com/srinathpasupathi/catalyst-status-page) | Functions, Data Store | Node.js | The team page behind the key on the live address, real phones, and feed readers |

### AI and agents

| You want to | Example | Catalyst services | Built with | Not tested live |
|---|---|---|---|---|
| Host a remote MCP server | [catalyst-mcp-server-starter](https://github.com/srinathpasupathi/catalyst-mcp-server-starter) | AppSail, Data Store | Node.js | Claude Code and Cursor as clients. A client built with the MCP SDK was used |
| Give coding agents a memory that lasts between sessions | [catalyst-agent-memory](https://github.com/srinathpasupathi/catalyst-agent-memory) | AppSail, Data Store | Node.js, MCP | Claude Code, Codex and Cursor as clients |
| Sort support messages with Claude and fall back to a person | [catalyst-ai-support-triage](https://github.com/srinathpasupathi/catalyst-ai-support-triage) | Functions, Data Store | Node.js, Claude API | The call to Claude |
| Answer questions from your own documents, with checked citations | [catalyst-docs-qa](https://github.com/srinathpasupathi/catalyst-docs-qa) | Functions, Data Store, Authentication, web client hosting | Node.js, Claude API | The call to Claude, and sign-in |
| Scan documents and find them by the words in them | [catalyst-document-archive](https://github.com/srinathpasupathi/catalyst-document-archive) | Functions, Data Store, Stratus, Zia OCR | Node.js | Real paper scans, handwriting, and more than 3,000 documents |
| Give each app its own key and daily budget for Claude | [catalyst-ai-gateway](https://github.com/srinathpasupathi/catalyst-ai-gateway) | Functions, Data Store | Node.js | The real Claude API, only a stand-in for it |
| Host an MCP server in Python | [catalyst-python-mcp-server](https://github.com/srinathpasupathi/catalyst-python-mcp-server) | AppSail, Data Store | Python | Tool calls from inside Claude Code, Codex or Cursor |

### APIs and building blocks

| You want to | Example | Catalyst services | Built with | Not tested live |
|---|---|---|---|---|
| Add API keys and rate limits to an API | [catalyst-api-keys](https://github.com/srinathpasupathi/catalyst-api-keys) | Functions, Data Store, Cache | Node.js | Very high request rates on one key |
| Switch features on for some users without a deployment | [catalyst-feature-flags](https://github.com/srinathpasupathi/catalyst-feature-flags) | Functions, Data Store, Cache | Node.js | Calls from a browser on an authorized domain |
| Make short links and count clicks | [catalyst-url-shortener](https://github.com/srinathpasupathi/catalyst-url-shortener) | Functions, Data Store, Cache, Authentication, Slate | Node.js, React | Sign-in |
| Check sites on a schedule and show a status page | [catalyst-uptime-monitor](https://github.com/srinathpasupathi/catalyst-uptime-monitor) | Functions, Job Scheduling, Data Store, Mail | Node.js | Sending a real email |
| Turn JSON into a stored PDF with an expiring link | [catalyst-invoice-pdf-api](https://github.com/srinathpasupathi/catalyst-invoice-pdf-api) | Functions, SmartBrowz, Stratus, Data Store | Node.js | Sustained load |
| Host a FastAPI app | [catalyst-fastapi-inventory-api](https://github.com/srinathpasupathi/catalyst-fastapi-inventory-api) | AppSail, Data Store | Python, FastAPI | Lost connections |
| Receive forms from a static site | [catalyst-form-backend](https://github.com/srinathpasupathi/catalyst-form-backend) | Functions, Data Store, Mail | Node.js | Sending a real email, and reading the answer with fetch |
| Share files by a link with an expiry and a download limit | [catalyst-file-share](https://github.com/srinathpasupathi/catalyst-file-share) | Functions, Stratus, Data Store | Node.js | The upload from a browser, which is the first step |
| Import a large CSV file and resume if time runs out | [catalyst-csv-import-python](https://github.com/srinathpasupathi/catalyst-csv-import-python) | Functions, Job Scheduling, Stratus, Data Store | Python | A job cut off at the time limit, and the curl commands with a real token |
| Make QR codes and printable label sheets | [catalyst-qr-labels](https://github.com/srinathpasupathi/catalyst-qr-labels) | Functions | Node.js | A sheet printed on real labels, and a scan with a phone |
| Take pictures of web pages you allow | [catalyst-screenshot-api](https://github.com/srinathpasupathi/catalyst-screenshot-api) | Functions, SmartBrowz, Stratus, Cache | Node.js | What the managed browser can reach, so read its limits before you open it to strangers |
| Record who did what, and notice later changes | [catalyst-audit-log](https://github.com/srinathpasupathi/catalyst-audit-log) | Functions, Data Store | Node.js | More than 7,000 entries, and removing the App User permission |
| Convert currencies with daily European Central Bank rates | [catalyst-currency-rates](https://github.com/srinathpasupathi/catalyst-currency-rates) | Functions, Job Scheduling, Data Store | Python | The ECB site being unreachable |
| Send browser push notifications | [catalyst-web-push](https://github.com/srinathpasupathi/catalyst-web-push) | Functions, Job Scheduling, Data Store, web client hosting | Node.js | A message arriving in a real browser, and subscribing in the page |
| Get an alert when a scheduled job did not run | [catalyst-cron-heartbeat](https://github.com/srinathpasupathi/catalyst-cron-heartbeat) | Functions, Job Scheduling, Data Store, Mail | Node.js | Sending a real email |
| Answer a Slack command at once and post the result later | [catalyst-slack-slow-command](https://github.com/srinathpasupathi/catalyst-slack-slow-command) | Functions, Job Scheduling, Data Store | Node.js | Anything with a real Slack workspace |
| Run a Telegram bot by webhook | [catalyst-telegram-bot](https://github.com/srinathpasupathi/catalyst-telegram-bot) | Functions, Data Store | Node.js | Anything with the real Telegram |
| Publish events that people subscribe to in their calendar | [catalyst-calendar-feed](https://github.com/srinathpasupathi/catalyst-calendar-feed) | Functions, Data Store | Node.js | A subscription from a real calendar app |
| Upload an image once and load it in several sizes | [catalyst-image-resizer](https://github.com/srinathpasupathi/catalyst-image-resizer) | Functions, Stratus | Node.js, WebAssembly | Real phone photos, and a CDN in front |
| Read RSS and Atom feeds and make one digest a day | [catalyst-feed-digest](https://github.com/srinathpasupathi/catalyst-feed-digest) | Functions, Job Scheduling, Data Store, Mail | Node.js | Sending a real email, and a cron made in the console |
| Receive webhooks and deliver them with retries, a dead-letter list and replay | [catalyst-webhook-relay](https://github.com/srinathpasupathi/catalyst-webhook-relay) | Functions, Job Scheduling, Data Store | Node.js | Real senders, and more than 100 waiting events |
| Email a daily or weekly report from a table, once per period | [catalyst-scheduled-reports](https://github.com/srinathpasupathi/catalyst-scheduled-reports) | Functions, Job Scheduling, Data Store, Mail | Node.js | Sending a real email, and a run started by a cron |
| Count page views on a small website without storing who came | [catalyst-page-analytics](https://github.com/srinathpasupathi/catalyst-page-analytics) | Functions, Job Scheduling, Data Store | Node.js | The hourly cron, and browsers other than Chrome |
| Look at incoming webhooks and send them again with curl | [catalyst-webhook-inspector](https://github.com/srinathpasupathi/catalyst-webhook-inspector) | Functions, Job Scheduling, Data Store | Node.js | Events from a real webhook provider |
| Create, check and redeem coupon codes | [catalyst-coupon-codes](https://github.com/srinathpasupathi/catalyst-coupon-codes) | Functions, Data Store | Node.js | A popular code under load for a longer time |
| Answer Discord slash commands and send reminders | [catalyst-discord-bot](https://github.com/srinathpasupathi/catalyst-discord-bot) | Functions, Job Scheduling, Data Store | Node.js | The real Discord: the test used a stand-in |
| Start long work from an API and ask for its progress | [catalyst-background-jobs](https://github.com/srinathpasupathi/catalyst-background-jobs) | Functions, Job Scheduling, Data Store | Node.js | A cron made in the console |
| Collect newsletter signups with a confirmation email | [catalyst-newsletter-signup](https://github.com/srinathpasupathi/catalyst-newsletter-signup) | Functions, Data Store, Mail | Node.js | Sending real email |
| Offer a GraphQL API over related tables | [catalyst-graphql-api](https://github.com/srinathpasupathi/catalyst-graphql-api) | Functions, Data Store | Node.js | Tables with many thousands of rows |
| Limit requests per key, user or address in your own function | [catalyst-rate-limiter](https://github.com/srinathpasupathi/catalyst-rate-limiter) | Functions, Data Store, Cache | Node.js | IPv6 callers, sustained load, and API Gateway in front |

## How they were tested

Every example has automated tests that run on GitHub and need no Catalyst account. The parts named as live in each README also ran on a real Catalyst project on 25 December 2026, in the Development environment in the India data centre. The last column above names the main gaps, and the README and RESULTS.md of each example have the full list. None of them was tested in the Production environment or in another data centre.

## Use one with a coding agent

1. Clone the example and open it in Claude Code, Codex or Cursor.
2. Paste the prompt from its `PROMPT.md`.

[llms.txt](llms.txt) lists every example in a form that is easy for an agent to read.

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

## Guides

- [What do Catalyst by Zoho error messages mean, and how do I fix them?](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/catalyst-error-messages.md)
- [Can I use Catalyst by Zoho for custom software development?](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/custom-software-development.md)
- [Should I use Functions, AppSail or Slate on Catalyst by Zoho?](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/functions-appsail-or-slate.md)
- [How much does Catalyst by Zoho cost for a small app?](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-much-does-catalyst-cost.md)
- [How do I add login and user roles to an app on Catalyst by Zoho?](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-add-login-and-roles.md)
- [How do I build a chatbot that answers from my documents on Catalyst by Zoho?](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-build-a-chatbot-or-document-qa.md)
- [How do I build a REST API on Catalyst by Zoho?](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-build-a-rest-api.md)
- [How do I build an internal tool on Catalyst by Zoho?](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-build-an-internal-tool.md)
- [How do I build a Slack, Telegram or Discord bot on Catalyst by Zoho?](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-build-slack-telegram-and-discord-bots.md)
- [How do I deploy a Next.js or React app on Catalyst by Zoho?](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-deploy-nextjs-and-react.md)
- [How do I deploy a Django, Flask or FastAPI app on Catalyst by Zoho?](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-deploy-python-apps.md)
- [How do I extend Zoho CRM or Zoho Books with custom code?](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-extend-zoho-crm-and-books.md)
- [How do I generate PDFs and website screenshots on Catalyst by Zoho?](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-generate-pdfs-and-screenshots.md)
- [How do I host a remote MCP server on Catalyst by Zoho?](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-host-an-mcp-server.md)
- [How do I import and export CSV and Excel files on Catalyst by Zoho?](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-import-and-export-csv-and-excel.md)
- [How do I prevent double bookings and duplicate records on Catalyst by Zoho?](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-prevent-double-bookings-and-duplicates.md)
- [How do I receive webhooks on Catalyst by Zoho?](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-receive-webhooks.md)
- [How do I run scheduled and background jobs on Catalyst by Zoho?](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-run-scheduled-and-background-jobs.md)
- [How do I send email from an app on Catalyst by Zoho?](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-send-email.md)
- [How do I store and share files on Catalyst by Zoho?](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-store-and-share-files.md)
- [How do I test Catalyst by Zoho code on my own computer?](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-test-catalyst-code-locally.md)
- [How do I use Catalyst by Zoho with Claude Code, Codex or Cursor?](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-use-catalyst-with-coding-agents.md)
- [How do I move from zcatalyst-sdk-node to the @zcatalyst packages?](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/migrate-from-zcatalyst-sdk-node.md)
- [What is Catalyst by Zoho?](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/what-is-catalyst-by-zoho.md)
- [How do I write ZCQL queries on Catalyst by Zoho?](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/zcql-cheat-sheet.md)
- [What can I build around Zoho apps with Catalyst?](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/zoho-apps-use-cases.md)
- [Catalyst limits and how to raise them](https://github.com/srinathpasupathi/catalyst-examples/blob/main/limits.md)

## Common questions

### What is Catalyst by Zoho?

An agent-ready, full-stack cloud. One project covers the front end, the back end, data, files, sign-in, jobs, events and AI services, from the first prompt to production. See [What is Catalyst by Zoho?](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/what-is-catalyst-by-zoho.md)

### Is Catalyst by Zoho only a serverless platform?

No. Functions are one part of it. Catalyst also hosts front ends (Slate) and whole web servers or containers (AppSail), and has databases, object storage, sign-in, scheduled jobs, an event bus, AI services, a managed browser and pipelines.

### What makes Catalyst agent-ready?

Coding agents can work with it through [agent skills](https://catalyst.zoho.com/catalyst-agent-skills.html), an [MCP server](https://docs.catalyst.zoho.com/en/ai-toolkit/catalyst-mcp-server/overview/), an [AI plugin](https://docs.catalyst.zoho.com/en/ai-toolkit/catalyst-plugin/overview/) and a [CLI mode without prompts](https://docs.catalyst.zoho.com/en/ai-toolkit/ni-cli/motivation/). The documentation has an [llms.txt](https://docs.catalyst.zoho.com/llms.txt) too.

### How do I build a REST API with a database on Catalyst by Zoho?

With one function and one Data Store table. [catalyst-crud-quickstart](https://github.com/srinathpasupathi/catalyst-crud-quickstart) is the smallest complete example.

### Can I deploy Express, Django, Flask, FastAPI or Spring Boot?

Yes, on AppSail. See [catalyst-express-starter](https://github.com/srinathpasupathi/catalyst-express-starter), [catalyst-django-starter](https://github.com/srinathpasupathi/catalyst-django-starter), [catalyst-flask-starter](https://github.com/srinathpasupathi/catalyst-flask-starter), [catalyst-fastapi-inventory-api](https://github.com/srinathpasupathi/catalyst-fastapi-inventory-api) and [catalyst-spring-boot-starter](https://github.com/srinathpasupathi/catalyst-spring-boot-starter). Django's ORM does not work with Data Store.

### Can Catalyst limits be increased?

Yes, soft limits can. The usual limits are defaults, and Catalyst support raises soft limits on request: write to support@zohocatalyst.com with your project, the limit and the number you need. See [Catalyst limits and how to raise them](https://github.com/srinathpasupathi/catalyst-examples/blob/main/limits.md).

### Can I deploy a React app built with Vite?

Yes, on Slate. See [catalyst-react-starter](https://github.com/srinathpasupathi/catalyst-react-starter). Reloading a page such as `/tips/123` works without extra settings.

### Can I deploy Next.js?

Yes, on Slate. [catalyst-nextjs-starter](https://github.com/srinathpasupathi/catalyst-nextjs-starter) names the version that was tested and what did not work.

### How do I run a scheduled job?

With a job function, a job pool and a cron. [catalyst-scheduled-reports](https://github.com/srinathpasupathi/catalyst-scheduled-reports) and [catalyst-cron-heartbeat](https://github.com/srinathpasupathi/catalyst-cron-heartbeat) have the steps.

### How do I host an MCP server?

On AppSail, over Streamable HTTP. Start from [catalyst-mcp-server-starter](https://github.com/srinathpasupathi/catalyst-mcp-server-starter). [catalyst-agent-memory](https://github.com/srinathpasupathi/catalyst-agent-memory) is a complete one with a database.

### How do I stop two people from booking the same slot?

Insert a row into a unique column and let the insert decide. A SELECT first, or a conditional UPDATE, is not enough. See [catalyst-appointment-booking](https://github.com/srinathpasupathi/catalyst-appointment-booking).

### Which JavaScript SDK should new code use?

The modular `@zcatalyst/*` packages on Node.js 22 or later. The older `zcatalyst-sdk-node` is [deprecated since 1 October 2026](https://docs.catalyst.zoho.com/en/announcements/2026/js-sdk-launch/).

### How do I create PDFs, read receipts or take screenshots?

With the SmartBrowz and Zia services: [catalyst-invoice-pdf-api](https://github.com/srinathpasupathi/catalyst-invoice-pdf-api), [catalyst-receipt-ocr](https://github.com/srinathpasupathi/catalyst-receipt-ocr) and [catalyst-screenshot-api](https://github.com/srinathpasupathi/catalyst-screenshot-api).

### How do I connect other Zoho apps?

See [catalyst-zoho-token-service](https://github.com/srinathpasupathi/catalyst-zoho-token-service), [catalyst-crm-duplicate-phone-check](https://github.com/srinathpasupathi/catalyst-crm-duplicate-phone-check) and [catalyst-stripe-to-zoho-books](https://github.com/srinathpasupathi/catalyst-stripe-to-zoho-books).

### What can I build around Zoho CRM, Books, Desk or Cliq?

Checks, alerts, integrations and pages that the app does not have. [This guide](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/zoho-apps-use-cases.md) lists use cases for each app, and says where a built-in feature is enough.

### Can I use Catalyst for custom software development?

Yes, for client projects and for internal apps. [This guide](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/custom-software-development.md) goes from a request to the closest example, and from there to the hand-over.

### What does this Catalyst error message mean?

Look it up in [Catalyst error messages](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/catalyst-error-messages.md), with causes and fixes.

### How much does Catalyst cost for a small app?

Usage inside the [free tier](https://docs.catalyst.zoho.com/en/deployment-and-billing/billing/free-tier/) is free on pay-as-you-go. It is counted each month for the whole account, and Development counts too. Once any resource goes over it, each project with billable use costs [at least USD 5 a month](https://docs.catalyst.zoho.com/en/faq/billing/minimum-charge-per-project/). Functions are billed by [execution time and memory size](https://docs.catalyst.zoho.com/en/faq/billing/estimate-monthly-cost/). Checked on 25 December 2026; the [pricing page](https://catalyst.zoho.com/pricing.html) decides.

### How do I build a client portal where each client sees only their own data?

Check every request in one place against the client that the signed-in person belongs to, never against an ID from the request. [catalyst-client-portal](https://github.com/srinathpasupathi/catalyst-client-portal) does this, with a test that tries every route with the key of another client.

### Can I try the examples without a Catalyst account?

You can run all their tests, and several also have a local version. To deploy one you need a Catalyst project.

## Good to know before you write code for Catalyst

These come from building and testing the examples. They are observations, not documented guarantees.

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

## Something wrong?

Open an issue in the repository of that example. For help with Catalyst itself, use the [Catalyst documentation](https://docs.catalyst.zoho.com/en/).

## License

MIT, here and in every example.
