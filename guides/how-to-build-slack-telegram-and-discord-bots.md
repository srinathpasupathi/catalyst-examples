# How do I build a Slack, Telegram or Discord bot on Catalyst by Zoho?

Give the chat service the URL of an Advanced I/O function on Catalyst by Zoho. The function checks that the message really comes from Slack, Telegram or Discord, stores it, and answers within the time that the service allows. Slow work goes to a job function, which posts the result later. No process has to run all day.

I work on Catalyst at Zoho. This guide is my own and not official documentation.

## How do the three services differ?

| | Slack command | Telegram bot | Discord command |
|---|---|---|---|
| How you prove the sender | HMAC signature with the signing secret | A secret header that you choose | Ed25519 signature with the public key |
| First answer | [Within 3 seconds](https://docs.slack.dev/interactivity/implementing-slash-commands) | A 2xx, or [it sends the update again](https://core.telegram.org/bots/api#setwebhook) | [Within 3 seconds](https://docs.discord.com/developers/interactions/receiving-and-responding) |
| Answer later | `response_url` | A normal API call with the bot token | Edit the deferred answer |
| Unique ID for repeats | `trigger_id` | Chat and message number | Interaction ID |

## How do I check a Slack request?

From [`functions/slack_command/verify.js`](https://github.com/srinathpasupathi/catalyst-slack-slow-command/blob/main/functions/slack_command/verify.js) in catalyst-slack-slow-command:

```js
  if (Math.abs(nowMs / 1000 - Number(timestamp)) > TOLERANCE_SECONDS) return false;
  const expected = 'v0=' + createHmac('sha256', secret).update(`v0:${timestamp}:`).update(body).digest('hex');
  // Hash both sides first so the comparison takes the same time whatever the lengths are.
  return timingSafeEqual(sha256(signature), sha256(expected));
```

Use the bytes as they arrived. If you parse the body and write it again, a changed space is enough to break the signature. The Discord example has the same kind of file for its public key.

## Is a serverless function quick enough for 3 seconds?

It was in the tests of 25 December 2026, in the Development environment. The deferred answer of the Discord example took at most 146 ms over 30 requests, and 643 to 776 ms as the first request after a deploy. The way from the chat service to the function was not part of that measurement.

Do little before the answer: check, store, start the job. If Catalyst has not confirmed the job after 1.5 seconds, both examples tell the user so and do not stay silent.

## How does the slow part work?

The command stores a row and submits a job with the row's ID. The [job function](https://docs.catalyst.zoho.com/en/serverless/help/functions/job-functions/) does the work, saves the result, and posts it. Because the result is saved first, a failed post can be repeated without doing the work again.

Watch two clocks. A job has 15 minutes by default, and Discord accepts edits of an answer for 15 minutes too. Set a shorter time limit of your own inside the job. Also keep `job_name` between 1 and 20 characters, or the submit call fails.

Many commands at one moment can meet the default concurrency of your project. [Here is how to raise it](https://github.com/srinathpasupathi/catalyst-examples/blob/main/limits.md).

## Which mistakes are common?

- **The bot token in a log.** Telegram's API address contains the token, and an error from `fetch` can quote that address. Write an error of your own.
- **Mentions from user text.** Somebody can type `@everyone` into a command. Switch mentions off in the message that you post.
- **A group that is not yours.** Anyone can add a public bot to a chat. Keep a list of allowed chat IDs.
- **Two reminders for one event.** Let each run claim the reminder with an insert into a unique column.

## What was not tested?

The examples ran live on Catalyst with signed test messages and stand-ins for the chat services. No real Slack workspace, Telegram bot or Discord server was connected. Try yours in a private channel first.

## When do I need something other than a webhook bot?

- The bot must see every message on a Discord server, or join voice. That needs a gateway connection that stays open, so use a server that runs all the time.
- You only want to post a notice. An incoming webhook of the chat service does it with one HTTP call.
- Your company uses Zoho Cliq. It has [bots and commands](https://www.zoho.com/cliq/help/platform/bots.html) of its own.

## Tested examples

- [catalyst-slack-slow-command](https://github.com/srinathpasupathi/catalyst-slack-slow-command): a slash command with a result later
- [catalyst-telegram-bot](https://github.com/srinathpasupathi/catalyst-telegram-bot): shared expenses for a group chat
- [catalyst-discord-bot](https://github.com/srinathpasupathi/catalyst-discord-bot): a `/remind` command with a cron

Related guides: [Webhooks](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-receive-webhooks.md), [Scheduled jobs](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-run-scheduled-and-background-jobs.md), [Document questions](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-build-a-chatbot-or-document-qa.md)

Signature code and the pages of the three services checked on 25 December 2026.
