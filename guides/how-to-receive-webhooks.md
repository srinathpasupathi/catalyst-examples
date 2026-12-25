# How do I receive webhooks on Catalyst by Zoho?

Receive webhooks on Catalyst by Zoho with an Advanced I/O function. Its URL is public, so check the sender's signature over the raw request body first. Then store the event under a unique ID and answer at once. Do slow work afterwards in a job. This way repeated, forged and early events do no harm.

I work on Catalyst at Zoho. This guide is my own and not official documentation.

## What should the function do, in order?

1. Read the raw bytes, and stop at a size that you choose.
2. Check the signature and the timestamp.
3. Insert the event into a table where the event ID is unique.
4. Answer 202 for a new event and 200 for one that you already have.
5. Let a [job function](https://docs.catalyst.zoho.com/en/serverless/help/functions/job-functions/) process the stored events.

If the insert fails for another reason, answer 500. Most senders then try again, and nothing is lost quietly.

## How do I check the signature?

This is from [`functions/webhook_receiver/verify.js`](https://github.com/srinathpasupathi/catalyst-webhook-relay/blob/main/functions/webhook_receiver/verify.js) in catalyst-webhook-relay. It follows the [Standard Webhooks](https://www.standardwebhooks.com/) format:

```js
  const expected = secrets.map((key) =>
    'v1,' + createHmac('sha256', key).update(`${id}.${timestamp}.`).update(body).digest('base64'));
  const ok = signatures.split(' ').some((given) => expected.some((want) => sameText(given, want)));
  return ok ? { ok: true, id } : { ok: false, reason: 'bad_signature' };
```

`body` is a Buffer with the bytes as they arrived, and `sameText` compares in constant time. Stripe, GitHub, Slack and Telegram each use a scheme of their own, so follow the sender's documentation for the header names and the signed text.

In the live test, the body reached the function byte for byte, including binary and empty bodies. The query did not: a repeated parameter arrived once, and `%20` became `+`. Sign and check the body, not the address.

## Why do I get the same event twice?

Senders repeat an event when your answer is late or gets lost. The unique column handles that, also when two copies arrive together. The Catalyst SDK can repeat an insert after a broken connection as well, so a `DUPLICATE_VALUE` error means only that the row exists. Read it back before you decide.

## What can go wrong before my code runs?

| Symptom | Reason | What to do |
|---|---|---|
| 401 with `Authorization: Bearer` | Catalyst answered first, in a test on 25 December 2026 | Use a header of your own, or a signature |
| 429 | Too many requests at the same moment | Rely on the sender's retries. The event was not stored |
| 405 for `HEAD` | Catalyst answers it itself | Let the sender check the address with `POST` or `GET` |
| The sender reports a timeout | Slow work inside the function | Store first, work later |

An [Advanced I/O function](https://docs.catalyst.zoho.com/en/serverless/help/functions/advanced-io/) can run for 30 seconds by default, but many senders give up much sooner. If you expect bursts, ask support about a higher concurrency before the launch: [how to ask](https://github.com/srinathpasupathi/catalyst-examples/blob/main/limits.md).

## How do I see what a sender really sends?

Point it at an inspector first. catalyst-webhook-inspector stores each request with its headers and body, and prints a curl command that sends it again. Remove the inspector's address from the sender when you are done, because real events can hold personal data.

## When do I not need a function for this?

- For events from Zoho CRM, Zoho Books or Data Store, [Signals](https://docs.catalyst.zoho.com/en/signals/getting-started/introduction/) already has publishers with their schemas.
- Signals also accepts [custom publishers](https://docs.catalyst.zoho.com/en/signals/help/publishers/create-publisher/custom-publishers/). That fits when you control the sender and want filters and several targets.
- If the events must be processed in a strict order or exactly once, a webhook with retries cannot promise it. Use a version number from the event, or a queue made for ordering.

## Tested examples

- [catalyst-webhook-relay](https://github.com/srinathpasupathi/catalyst-webhook-relay): signature check, retries, a dead-letter list and replay
- [catalyst-webhook-inspector](https://github.com/srinathpasupathi/catalyst-webhook-inspector): look at requests and send them again
- [catalyst-stripe-to-zoho-books](https://github.com/srinathpasupathi/catalyst-stripe-to-zoho-books): the Stripe signature scheme
- [catalyst-telegram-bot](https://github.com/srinathpasupathi/catalyst-telegram-bot): a secret header instead of a signature

They were tested with made-up events and stand-ins, not with the real Stripe or Telegram.

Related guides: [Scheduled jobs](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-run-scheduled-and-background-jobs.md), [Zoho CRM and Books](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-extend-zoho-crm-and-books.md), [Chat bots](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-build-slack-telegram-and-discord-bots.md)

Signature code and Signals pages checked on 25 December 2026.
