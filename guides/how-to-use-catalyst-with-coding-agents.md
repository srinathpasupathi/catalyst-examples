# How do I use Catalyst by Zoho with Claude Code, Codex or Cursor?

Catalyst by Zoho is an agent-ready, full-stack cloud. To build on it with a coding agent, start from a tested example and let the agent read its `AGENTS.md` before it writes code. Give it the current documentation page for each service, and connect the Catalyst AI Plugin or MCP server if it should work in the console. Approve the project and every deploy yourself.

I work on Catalyst at Zoho. This guide is my own and not official documentation.

## Which files should I give the agent?

| File | What it adds |
|---|---|
| [`AGENTS.md` of catalyst-crud-quickstart](https://raw.githubusercontent.com/srinathpasupathi/catalyst-crud-quickstart/main/AGENTS.md) | A function with a database from nothing, and old code that must not be copied |
| [`llms.txt` of catalyst-examples](https://raw.githubusercontent.com/srinathpasupathi/catalyst-examples/main/llms.txt) | A list of examples, to find the closest one |
| `PROMPT.md` in each example | Steps from the clone to the first request |
| A documentation page as Markdown | The help pages have a [copy button](https://docs.catalyst.zoho.com/en/ai-toolkit/context-serve/) for this |

Older articles matter here. The previous Node.js SDK is [deprecated since 1 October 2026](https://docs.catalyst.zoho.com/en/announcements/2026/js-sdk-launch/), and an agent may still write `require('zcatalyst-sdk-node')` from memory. New code uses the `@zcatalyst/*` packages.

## Which tools can I connect?

- **Agent skills:** the [skills](https://catalyst.zoho.com/catalyst-agent-skills.html) teach an agent which Catalyst service to use and how.
- **Claude Code and Codex:** the [Catalyst AI Plugin](https://docs.catalyst.zoho.com/en/ai-toolkit/catalyst-plugin/install-catalyst-ai-plugin/) brings skill files and an MCP server.
- **Cursor:** add the [Dynamic MCP server](https://docs.catalyst.zoho.com/en/ai-toolkit/catalyst-mcp-server/connect-catalyst-mcp/dynamic-mcp/connect-dynamic-mcp-cursor/) in its settings.
- **Every agent with a terminal:** the Catalyst CLI has a [non-interactive mode](https://docs.catalyst.zoho.com/en/ai-toolkit/ni-cli/ni-commands/), switched on with `-ni`. It stops with an error when an answer is missing, instead of waiting.

These tools can change a real project. Begin in the Development environment.

## What does a good prompt look like?

These steps are from [`PROMPT.md`](https://github.com/srinathpasupathi/catalyst-crud-quickstart/blob/main/PROMPT.md) in catalyst-crud-quickstart:

```text
1. Clone the repo. Read AGENTS.md and README.md before you change anything.
2. Check that Node.js is version 22 or later. Run "npm run setup" and "npm test". Stop if a test fails.
5. Show me my Catalyst projects ("catalyst project:list") and ask which one to use. Do not pick one yourself.
9. Show me what will be deployed and wait for my yes. Then run "catalyst deploy --only functions:products_api".
```

It names the files, gives a point to stop, and leaves the choice of project and the deploy to you. Put secrets into the config file yourself, so they never appear in the chat.

## What should I check in the agent's code?

- `zcAuth.init` is awaited in every request, with a `scope`.
- Each service class gets the app, as in `new Datastore(app)`, so calls run with the scope you chose.
- Every route checks a key or a user before it reads or writes.
- A `SELECT` has a `LIMIT`, and the code reads further pages.
- Two requests at once cannot both win. Look for an insert into a unique column, not a search before a save.
- Only checked values go into a ZCQL string.
- Errors are logged with chosen fields, such as code and message, never as a whole object.
- `catalyst-config.json` with real values is ignored by Git.

Then ask the agent for the evidence: the test output, and the answers to a wrong key, a wrong input and a repeated request on the deployed URL. Tests against a fake do not prove that a deploy works.

## What if the agent says that Catalyst cannot do something?

Ask for the page it relies on. Many values in the documentation are defaults, and support can raise soft limits on request. The [page about limits](https://github.com/srinathpasupathi/catalyst-examples/blob/main/limits.md) has a short section for agents.

## When is a coding agent the wrong helper?

Do not let one work alone on Production data, on payments, or on access rules that nobody reviews. If you only want to change a column or read a log, the console is quicker. And if you cannot judge the code, ask a developer to read it before customers use it.

## Tested examples

- [catalyst-crud-quickstart](https://github.com/srinathpasupathi/catalyst-crud-quickstart): give this one to the agent first
- [catalyst-mcp-server-starter](https://github.com/srinathpasupathi/catalyst-mcp-server-starter): your own tools for the agent
- [catalyst-agent-memory](https://github.com/srinathpasupathi/catalyst-agent-memory): notes that last between sessions

The code of these examples was tested. Their prompts and client setups were not tested with each agent.

Related guides: [Local tests](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-test-catalyst-code-locally.md), [MCP server](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-host-an-mcp-server.md), [REST API](https://github.com/srinathpasupathi/catalyst-examples/blob/main/guides/how-to-build-a-rest-api.md)

Plugin, MCP and CLI pages checked on 25 December 2026.
