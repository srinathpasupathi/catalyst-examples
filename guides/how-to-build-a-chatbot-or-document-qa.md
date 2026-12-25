# How do I build a chatbot that answers from my documents on Catalyst by Zoho?

On Catalyst by Zoho you can use the RAG feature of QuickML, where you upload documents and ask questions, or write your own function that finds matching passages in Data Store and sends them to a language model such as Claude. Ask for citations either way, and let the bot say when the documents do not contain an answer.

I work on Catalyst at Zoho. This guide is my own and not official documentation.

## Should I use QuickML or write my own?

| | [QuickML RAG](https://docs.catalyst.zoho.com/en/quickml/help/generative-ai/rag/) | Your own function |
|---|---|---|
| Work | Upload documents, then chat or use the API | Code for storing, searching and asking |
| Finding passages | By meaning, with embeddings | In the example, by shared words |
| Language model | The ones that QuickML offers | Any that has an API |
| Data centres | US, IN, EU and CA, according to the page | Wherever functions run |
| Choose it when | You want a result without building search | You need your own rules, tables or page |

QuickML also has [LLM Serving](https://docs.catalyst.zoho.com/en/quickml/help/generative-ai/llm-serving/), if you want a hosted model and no document search. Neither feature was part of the tests behind this guide.

## How does the version with my own code work?

1. An editor saves a document. The function cuts it into passages by heading and stores them.
2. A question comes in. The function scores the passages by the words they share with it.
3. If nothing matches, it answers "not found" and does not call the model.
4. Otherwise it sends the closest passages, each as a document of its own.
5. It checks that every quote in the answer really is in the passage, and shows the source.

## How do I get citations?

This part is from [`functions/docs_qa/lib/claude.js`](https://github.com/srinathpasupathi/catalyst-docs-qa/blob/main/functions/docs_qa/lib/claude.js) in catalyst-docs-qa:

```js
            // One document per passage. With citations on, the API returns the exact
            // text it used and which document it came from.
            ...passages.map((p) => ({
              type: 'document',
              source: { type: 'text', media_type: 'text/plain', data: p.body },
              title: p.document,
              ...(p.heading && { context: `Section: ${p.heading}` }),
              citations: { enabled: true },
            })),
```

The [Claude documentation](https://platform.claude.com/docs/en/build-with-claude/citations) explains the answer format. The storing, searching and "not found" parts ran live on 25 December 2026. **The call to the model did not**, so judge the answers with your own documents.

## What should the bot never do?

- **Guess.** Tell it to use only the documents, and to reply with a fixed word if they do not help. Your code can recognize that word.
- **Obey a document.** A file can contain sentences that look like instructions. Say in the system prompt that documents are reference material.
- **Show the wrong files.** If people may see different documents, filter by permission before the search, not after the answer.
- **Hold the key in the page.** The model's API key stays in the function's environment variables.
- **Spend without a stop.** Require a sign-in, and count the questions per person.

## How do I keep within the time of a request?

A model can need many seconds. The example gives it 20 and does not retry, because an [Advanced I/O function](https://docs.catalyst.zoho.com/en/serverless/help/functions/advanced-io/) runs for 30 seconds by default. For long answers, start a job and let the page ask for the result. File sizes and run times are starting values, and [this page](https://github.com/srinathpasupathi/catalyst-examples/blob/main/limits.md) tells you how to request others.

## Can it read scanned documents?

Yes, with a step before. [Zia OCR](https://docs.catalyst.zoho.com/en/zia-services/help/optical-character-recognition/introduction/) turns pictures and PDFs into text. In the live test, printed English was read exactly, most Spanish accents were lost, and a file with 20 pages took too long for one request. Real paper scans and handwriting were not tested. Read a sample of your own pages before you trust the text.

## When is a chatbot the wrong answer?

- There are ten questions that everybody asks. Write a page with ten answers.
- People know the word they are looking for. A search box is quicker and cannot invent anything.
- A wrong answer can hurt somebody, as with medicine or law. Let a person reply.

## Tested examples

- [catalyst-docs-qa](https://github.com/srinathpasupathi/catalyst-docs-qa): questions about Markdown files, with quotes
- [catalyst-document-archive](https://github.com/srinathpasupathi/catalyst-document-archive): OCR and search without a language model
- [catalyst-ai-support-triage](https://github.com/srinathpasupathi/catalyst-ai-support-triage): sorts messages, and passes unclear ones to a person

Related guides: [MCP server](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-host-an-mcp-server.md), [Files](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-store-and-share-files.md), [Chat bots](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-build-slack-telegram-and-discord-bots.md)

QuickML, OCR and Claude pages checked on 25 December 2026.
