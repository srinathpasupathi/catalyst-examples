# How do I host a remote MCP server on Catalyst by Zoho?

Host a remote MCP server on Catalyst by Zoho as an AppSail app that answers Streamable HTTP requests on one route, such as `/mcp`. Keep it stateless, check a bearer token before anything else, and store data in Data Store. AppSail gives the app a public HTTPS address that you add to Claude Code, Cursor or another client.

I work on Catalyst at Zoho. This guide is my own and not official documentation.

This guide is about running **your own** MCP server code. To let an agent manage your Catalyst projects instead, connect it to the official [Catalyst MCP server](https://docs.catalyst.zoho.com/en/ai-toolkit/catalyst-mcp-server/overview/).

## Is this the same as the Catalyst MCP server?

No. The [Catalyst MCP server](https://docs.catalyst.zoho.com/en/ai-toolkit/catalyst-mcp-server/overview/) is a finished server from Zoho that lets an agent work in your Catalyst console. This page is about hosting a server that you write, with your own tools.

## Why AppSail and not a function?

[AppSail](https://docs.catalyst.zoho.com/en/serverless/help/appsail/introduction/) runs a normal web server, so the official MCP SDK and Express work without changes. It also passed the `Authorization` header through to the app in the live test. MCP clients send their token there. An Advanced I/O function did not receive `Bearer` tokens in the same round of tests.

## What does the server code look like?

This part comes from [`appsail/app.js`](https://github.com/srinathpasupathi/catalyst-mcp-server-starter/blob/main/appsail/app.js) in catalyst-mcp-server-starter:

```js
  app.post('/mcp', express.json({ limit: '100kb' }), async (req, res) => {
    // Stateless: a new server and transport for every request. AppSail can run several
    // instances and stop idle ones, so a session kept in memory would get lost.
    const notes = createNotes(() => createStore(req));
    const server = createMcpServer({ notes, canWrite: req.canWrite });
    const transport = new StreamableHTTPServerTransport({
      sessionIdGenerator: undefined,
      enableJsonResponse: true,
    });
```

`createMcpServer` registers the tools. The token check runs before this route.

## How do I keep it safe?

- Compare the token with `crypto.timingSafeEqual`, and refuse everybody if no token is configured.
- Check the `Origin` header. Desktop clients do not send one, but browsers do.
- Give read-only clients a second token, and do not register the writing tools for them.
- Treat stored text as information. Anyone who can add a note can write text that tries to steer the agent that reads it. Tell clients so in the server instructions.
- Log chosen fields, never the request headers.

## How do I connect a client?

For Claude Code, the README of the starter has this command:

```bash
claude mcp add --transport http team-notes https://YOUR_APP_URL/mcp --header "Authorization: Bearer your-token"
```

It follows the [Claude Code documentation](https://code.claude.com/docs/en/mcp). The live test used a client built with the official MCP SDK. Claude Code and Cursor themselves were not part of it, so check the connection once with yours.

## What should I plan for on AppSail?

- Listen on the port in `X_ZOHO_CATALYST_LISTEN_PORT`. By default, an app has [10 seconds](https://docs.catalyst.zoho.com/en/serverless/help/appsail/appsail-basics/) to start listening.
- A tool call has 30 seconds by default. For longer work, let the tool start a job and add a second tool that reads the result.
- Upload `node_modules` with the app. AppSail does not install packages.
- Keep nothing important in memory or on the disk of the instance.

If your server meets one of these defaults, read [which limits can be raised](https://github.com/srinathpasupathi/catalyst-examples/blob/main/limits.md).

## When should I not host my own MCP server here?

- **Only you use it, on one computer.** A local server over stdio needs no hosting and no token.
- **You must know which person did what.** A shared token cannot tell. Use OAuth with one account per person.
- **Your clients only support OAuth sign-in.** The starter does not offer it.
- **You need search by meaning.** The starter only matches words.
- **You want an agent to use existing Zoho apps.** Look at [Zoho MCP](https://www.zoho.com/mcp/) before you write tools for them.

## Tested examples

- [catalyst-mcp-server-starter](https://github.com/srinathpasupathi/catalyst-mcp-server-starter): four tools for shared team notes, with a full and a read-only token
- [catalyst-agent-memory](https://github.com/srinathpasupathi/catalyst-agent-memory): memory for coding agents, with separate spaces and revisions

Both ran on a live project with the official MCP client. Their RESULTS.md files show the requests and answers.

Related guides: [Coding agents](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-use-catalyst-with-coding-agents.md), [Functions, AppSail or Slate](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/functions-appsail-or-slate.md), [Document questions](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-build-a-chatbot-or-document-qa.md)

Server code, AppSail pages and client command checked on 25 December 2026.
