# The MCP server we add: DeepWiki

Type these three values into the **Add MCP server** form in Copilot Studio (step 6), then choose the sign-in type (step 7).

| Field | What to type |
|---|---|
| **Server name** | `DeepWiki` |
| **Server description** | `Answers questions about public GitHub projects using their DeepWiki documentation. Use it for any question about a GitHub repository.` |
| **Server URL** | `https://mcp.deepwiki.com/mcp` |
| **Authentication** | **None** (DeepWiki is a public server with no sign-in) |

The agent reads the name and the description to decide when to call the server, so keep the description short and specific.

## What DeepWiki is

DeepWiki is run by Cognition. At the time of making this tutorial (December 2026) its MCP server is free, needs no sign-in, and covers **public** GitHub projects that DeepWiki has indexed. It cannot see private repositories.

Its three tools, as Copilot Studio lists them:

| Tool | What it does |
|---|---|
| **Read wiki structure** | Gets a list of documentation topics for a GitHub repository. |
| **Read wiki contents** | Views documentation about a GitHub repository. |
| **Ask wiki question** | Asks any question about a GitHub repository and gets an answer grounded in its DeepWiki. |

The address ends in `/mcp`: that is the **streamable HTTP** kind of MCP server, which Copilot Studio supports.

Official page: [DeepWiki MCP server](https://docs.devin.ai/work-with-devin/deepwiki-mcp)

## The three sign-in choices

| Choice | When to use it |
|---|---|
| **None** | The server is open to anyone, like DeepWiki. |
| **API key** | The server wants a secret code sent with each request. |
| **OAuth 2.0** | Each person signs in with their own account. |

## Before you share or publish the agent

- **Only connect servers you trust.** The server receives what your agent sends it. Check who runs it and what its tools do.
- **Never send private or company data to a public server.** At work, your organization's data policies decide which tools are allowed.
- After you add the server, the tool's **Authentication** shows **End user account**. Microsoft's docs explain that each person who uses the agent may be asked to connect with their own account the first time the tool runs. See [Configure user authentication for tools](https://learn.microsoft.com/en-us/microsoft-copilot-studio/configure-enduser-authentication).
