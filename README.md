# Caramel AI GitHub Guide: connect an MCP server to a Copilot Studio agent

**HERE AND NOW AI** · AI is Good · [hereandnowai.com](https://hereandnowai.com)

**Connect an outside MCP server to your AI agent by typing its web address, with no code.** This repository holds everything you need to build **Caramel AI GitHub Guide**, an agent in Microsoft Copilot Studio that explains public GitHub projects in plain words. Its answers come from **DeepWiki**, an MCP server that someone else runs and that is not in Copilot Studio's built-in list.

> Sample material for learning. This project is not a product of, or endorsed by, Microsoft, GitHub or Cognition.

## What we build

| Piece | The everyday picture | In this repository |
|---|---|---|
| **Instructions** | The agent's job description and house rules | [instructions/agent-instructions.md](instructions/agent-instructions.md) |
| **MCP server** | A service with a menu of tools the agent can call | [mcp-server/deepwiki.md](mcp-server/deepwiki.md): name, description, URL, sign-in |
| **Tests** | Four questions that check the agent behaves | [docs/test-prompts.md](docs/test-prompts.md) |

An **MCP server** offers a menu of tools. **MCP (Model Context Protocol)** is the shared language both sides speak, like a USB-C plug: any agent that speaks MCP can use the tools of any server that speaks it.

## Folder map

```text
copilot-studio-mcp-agent/
├── README.md                   you are here
├── LICENSE                     MIT
├── instructions/
│   └── agent-instructions.md   paste into the Instructions box (step 3)
├── mcp-server/
│   └── deepwiki.md             what to type in the Add MCP server form (steps 6 and 7)
└── docs/
    ├── build-steps.md          the nine steps in plain words
    ├── test-prompts.md         four prompts to test your agent (step 9)
    └── bonus/                  extra reading, not covered in the video
```

## Build it in nine steps

1. **New agent:** in [Copilot Studio](https://copilotstudio.microsoft.com), choose the **Agent** card.
2. **Name it:** `Caramel AI GitHub Guide`.
3. **Instructions:** paste [instructions/agent-instructions.md](instructions/agent-instructions.md) into **Instructions**.
4. **No tools yet:** remove the default tool **Work IQ** and the knowledge source **Search all websites**.
5. **Model:** pick one from "Efficient for everyday tasks" (we used GPT 6 Luna).
6. **Server address:** Tools, **+**, **MCP** tab, **+ Add**, **Model Context Protocol (MCP)**. Type the server name, description and URL from [mcp-server/deepwiki.md](mcp-server/deepwiki.md): `https://mcp.deepwiki.com/mcp`.
7. **Sign-in: None:** DeepWiki is public, so keep **Authentication** on **None**, then **Add**.
8. **Connection:** **Create new connection**, **Create**, **Add**. DeepWiki's three tools appear.
9. **Test:** in **Preview**, with **Debug mode** on, run the four prompts in [docs/test-prompts.md](docs/test-prompts.md).

Every step in more detail: [docs/build-steps.md](docs/build-steps.md).

## Honest limits

- **Only connect servers you trust.** The server receives what your agent sends it.
- **Never send private or company data to a public server.** At work, your organization's data policies decide which tools are allowed.
- **DeepWiki only knows public projects it has indexed.** It cannot see private repositories.
- **Before you publish:** the tool's authentication says **End user account**, so each person who uses the agent may be asked to connect with their own account the first time the tool runs ([Microsoft Learn](https://learn.microsoft.com/en-us/microsoft-copilot-studio/configure-enduser-authentication)).
- **Answers can be wrong.** The agent is told to answer only from what the tools return, but AI can still make mistakes.
- Adding an MCP server by address is a **preview** feature at the time of making this tutorial (December 2026). Copilot Studio's screens change from time to time; if a label looks different, look for the closest match.

## Official links

- Microsoft Copilot Studio: https://copilotstudio.microsoft.com
- Add an MCP server to your agent (Microsoft Learn): https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/tools-add-mcp-server
- Configure user authentication for tools (Microsoft Learn): https://learn.microsoft.com/en-us/microsoft-copilot-studio/configure-enduser-authentication
- DeepWiki MCP server: https://docs.devin.ai/work-with-devin/deepwiki-mcp
- What is the Model Context Protocol: https://modelcontextprotocol.io/docs/getting-started/intro

## Bonus (not covered in the video)

You don't need this to follow the video. It is extra reading on [connecting Veeva Vault, PTC Windchill and SAP Ariba](docs/bonus/connect-veeva-windchill-ariba.md), based on public vendor documentation; we have not tested these three systems.

Ten more agents to build, with exact steps and sample files: [Agent 1](docs/bonus/agent-01-work-instruction-assistant.md) · [2](docs/bonus/agent-02-root-cause-coach.md) · [3](docs/bonus/agent-03-training-quiz.md) · [4](docs/bonus/agent-04-nonconformance-report-drafter.md) · [5](docs/bonus/agent-05-machine-troubleshooting-assistant.md) · [6](docs/bonus/agent-06-shift-handover.md) · [7](docs/bonus/agent-07-pfmea-assistant.md) · [8](docs/bonus/agent-08-downtime-and-scrap-analyzer.md) · [9](docs/bonus/agent-09-capa-follow-up.md) · [10](docs/bonus/agent-10-engineering-change-impact.md). All use made-up data.

## License

MIT, see [LICENSE](LICENSE). Microsoft and Copilot Studio are trademarks of the Microsoft group of companies. GitHub is a trademark of GitHub, Inc. DeepWiki is a product of Cognition.

## HERE AND NOW AI

HERE AND NOW AI helps people take AI to production. To collaborate, or to build an AI integration, an AI project or an AI product, contact us: [info@hereandnowai.com](mailto:info@hereandnowai.com) · +91 996 296 1000

[Website](https://hereandnowai.com) · [Blog](https://hereandnowai.com/blog) · [YouTube](https://youtube.com/@hereandnow_ai) · [LinkedIn](https://www.linkedin.com/company/hereandnowai/) · [Instagram](https://instagram.com/hereandnow_ai) · [X](https://x.com/hereandnowai) · [Facebook](https://www.facebook.com/hereandnowai) · [GitHub](https://github.com/hereandnowai) · [WhatsApp channel](https://whatsapp.com/channel/0029VbDZAwfJ3juzZVehEB1x)
