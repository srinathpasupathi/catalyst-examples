# How do I send email from an app on Catalyst by Zoho?

Verify your domain and sender address in the Mail component of Catalyst by Zoho, then call `sendMail` from a function with the `@zcatalyst/mail` package. Save the reason for the email in a table first, under a unique key. A repeated request or an overlapping job then cannot send the same message a second time.

I work on Catalyst at Zoho. This guide is my own and not official documentation.

## What do I set up first?

1. Open Mail in the console and [add a sender address](https://docs.catalyst.zoho.com/en/cloud-scale/help/mail/email-configuration/).
2. Verify the address and its domain. The documentation asks for both.
3. Decide who delivers: the built-in client, or your own provider [through SMTP](https://docs.catalyst.zoho.com/en/cloud-scale/help/mail/introduction/).

## What does the code look like?

From [`functions/scheduled_report/catalyst.js`](https://github.com/srinathpasupathi/catalyst-scheduled-reports/blob/main/functions/scheduled_report/catalyst.js) in catalyst-scheduled-reports:

```js
    // One call can deliver more than one copy: if the connection breaks, the SDK sends the request again.
    // The claim above still keeps every other run from sending the same period.
    sendMail: ({ from, to, subject, html }) =>
      mail.sendMail({ from_email: from, to_email: to, subject, content: html, html_mode: true })
```

`mail` is `new Mail(app)`. **No real email was sent in the tests of the examples.** They used a stand-in or a dry run, so send one to yourself before you rely on it.

## How do I avoid sending it twice?

| Result of the call | What to do |
|---|---|
| Accepted | Mark the row as sent |
| Refused, for example a sender that is not verified | Release the row, fix the reason, send again |
| No clear answer | Keep the row and look whether it arrived. A blind retry can send a second copy |

The claim is an insert into a unique column, such as `report-2026-12-25`. In the live test, 20 runs started together for one day, and one of them reached the email step.

## Should I send it during the request?

A single notification can go out in the request, if you set a time limit for it. The form example waits up to 10 seconds, and the visitor gets a normal answer even when the email fails, because the submission is already stored.

Lists, reports and reminders belong in a [job function](https://docs.catalyst.zoho.com/en/serverless/help/functions/job-functions/), so that nobody waits for them.

## How many people can one email go to?

The [SDK page](https://docs.catalyst.zoho.com/en/sdk/javascript/v1/cloudscale/mail/send-email/) lists these values for one call, by default: 10 addresses in To, 10 in CC, 5 in BCC, and 5 attachments with 15 MB together. Ask support if your case needs more. [This page](https://github.com/srinathpasupathi/catalyst-examples/blob/main/limits.md) says what to write.

Never put customers who do not know each other into one To field. Each of them would see the other addresses.

## What makes an email safe and readable?

- Escape everything that a person typed before it goes into HTML. A name can contain a link.
- Do not take the recipient from a public form. Otherwise strangers can use your app to send spam.
- Put the visitor's address into Reply-To, and keep your verified address as the sender.
- Send links to private files that expire, not the file itself.
- Write the subject with a date or a number, so that people can find it again.
- Log the row ID and the error code. Leave out addresses and content.

## When is a different service the better choice?

- **Newsletters and campaigns.** You need consent, an unsubscribe link and a list of bounced addresses. [Zoho Campaigns](https://www.zoho.com/campaigns/) is made for that.
- **Alerts for your own team.** A message in Slack, Telegram or Discord often gets read sooner.
- **Legal deadlines.** An accepted email is not proof that somebody read it.

## Tested examples

- [catalyst-scheduled-reports](https://github.com/srinathpasupathi/catalyst-scheduled-reports): a daily or weekly summary of a table
- [catalyst-form-backend](https://github.com/srinathpasupathi/catalyst-form-backend): a notice for each form that arrives
- [catalyst-feed-digest](https://github.com/srinathpasupathi/catalyst-feed-digest): new articles from several feeds in one email
- [catalyst-cron-heartbeat](https://github.com/srinathpasupathi/catalyst-cron-heartbeat): one alert when a job is late

Related guides: [Scheduled jobs](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-run-scheduled-and-background-jobs.md), [PDFs and screenshots](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-generate-pdfs-and-screenshots.md), [Chat bots](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-build-slack-telegram-and-discord-bots.md)

Mail pages and SDK values checked on 25 December 2026.
