# Connect an MCP server to Microsoft Copilot Studio
## Veeva Vault, PTC Windchill, SAP Ariba

HERE AND NOW AI · www.hereandnowai.com

Written in December 2026 from public vendor documentation. **None of the three systems below has been tested by us.** Screen labels can differ in your version.

---

## 1. The idea in one line

An MCP server is a service at a web address that offers **tools** to an AI agent. Connect the address, sign in, and the agent can use those tools.

## 2. Before you start

- [ ] You can sign in to Copilot Studio and create an agent.
- [ ] You have an account on the business system (Veeva, Windchill or Ariba).
- [ ] The system's address is reachable from the internet. Copilot Studio runs in the cloud, so a server behind a firewall or VPN needs IT's help.
- [ ] Your admin allows custom MCP servers (data policies can block them).

## 3. Steps in Copilot Studio (same for every server)

1. Open your agent and go to **Build > Tools**, then click **+**.
2. Click **Add** next to the search bar, then **Model Context Protocol (MCP)**.
3. Fill in:
   - **Server name**
   - **Server description** (say what the server is for; the agent reads this)
   - **Server URL**
   - **Authentication**: None, API key, or OAuth 2.0
4. Click **Add**.
5. Select or create a connection.
6. Check that the tools are listed, then **Save**.
7. Open **Preview** and ask: `What can you do with this system?` Then try one read-only question.

---

## 4. Veeva Vault

**Vault AI must be enabled on your Vault.**

### 4.1 Find the Server URL
1. Sign in to your Vault.
2. Look at the address bar, for example `https://yourcompany.veevavault.com/ui/...`
3. Keep the host and add `/api/ai/mcp`:

```
https://yourcompany.veevavault.com/api/ai/mcp
```

Do not use a general login page such as `login.veevavault.com`.

### 4.2 Create the token
1. Open the user menu, then **User Profile**.
2. Find **API Access Tokens** and click **Create**.
3. Enter a name, for example `copilot-studio`. The default expiry is 30 days.
4. Click **Create**, then the copy icon. The token starts with `veeva-vault-` and is **shown only once**.

If you don't see **API Access Tokens**, ask your Vault admin:
- Enable it: **Admin > Settings > General Settings > User Object > API Access Tokens**
- Give you the permission **Application: API: Access API**
- VeevaID logins cannot create these tokens.

### 4.3 Enter it in Copilot Studio

| Field | Value |
|---|---|
| Server name | `veeva-vault` |
| Server description | `Read documents and records in our Veeva Vault.` |
| Server URL | `https://<your-vault-host>/api/ai/mcp` |
| Authentication | **API key** (not OAuth 2.0) |
| Header name | `Authorization` |
| Value | `Bearer <your token>` |

Some tools also need the **Agents: Execute** permission, and agents and actions must be **Active** with **API Access** set to Yes to appear as tools.

---

## 5. PTC Windchill

Windchill's MCP server is part of the **Windchill AI Assistant** plugin. Ask your Windchill admin whether it is installed and licensed, and whether your Windchill version supports it.

### 5.1 Server URL
```
https://<windchill-host>/Windchill/WCPlugins/wcaiassistant/mcp
```
`<windchill-host>` is the full host name of your Windchill server.

### 5.2 Sign-in: basic or single sign-on
PTC documents **basic authentication** and **single sign-on (SSO)**.

PTC's basic example sends **three** headers:

| Header | Value |
|---|---|
| `Authorization` | `Basic <base64 of username:password>` |
| `X-XSRF-TOKEN` | `<xsrf-token>` |
| `Cookie` | `XSRF-TOKEN=<same xsrf-token>` |

The page does not say how to get the XSRF token. Ask your admin.

### 5.3 In Copilot Studio (the catch)
The **API key** option may only let you send one header, so this three-header sign-in may not work directly. We have not confirmed this either way. Likely routes, to agree with your admin:
- Set up single sign-on (PTC has a separate page on connecting MCP clients using SSO).
- Put a small go-between (proxy) server in front that adds the headers.

Base64 is **not** encryption. Treat that value like your password.

---

## 6. SAP Ariba

We found **no official SAP MCP server for Ariba**. Options to discuss with IT:

1. **A third-party MCP server**, for example [CData](https://www.cdata.com/drivers/saparibasource/mcp/). Check cost, licence, what it can read or change, and where your data goes.
2. **Build one on Ariba's APIs**, for example through SAP API Management.

Then connect it with the steps in section 3, using the sign-in that the server requires.

---

## 7. Practice demo (no login needed)

| Field | Value |
|---|---|
| Server name | `DeepWiki` |
| Server URL | `https://mcp.deepwiki.com/mcp` |
| Authentication | **None** |

Ask: `In simple words, what does the GitHub project microsoft/markitdown do?`

## 8. Safety

- A token or login is **one person's identity**. Anyone using the agent may act as that person. Use a test account with read-only access where you can.
- Never paste a token or password into a chat, a document, a slide or a shared screen.
- The outside server receives what you send it. Don't send private data to servers you don't trust.
- Delete tokens you no longer need.

## 9. If something fails

| What you see | Check |
|---|---|
| 401 Unauthorized | Token expired or wrong; token and URL are from different Vaults; `Bearer ` is missing |
| No tools listed | Vault AI or the Windchill plugin not enabled; your permissions or licence |
| Cannot reach the server | Address wrong, or the server is behind a firewall or VPN |
| Add button greyed out | A required field is empty |
| Blocked by policy | Ask your Power Platform admin about data policies |

## Sources

- Veeva: [Connect other MCP clients](https://limited.veevavault.dev/ai/vault-ai-mcp/getting-started/connect-other-mcp-clients/), [Authentication](https://limited.veevavault.dev/ai/vault-ai-mcp/getting-started/authentication/), [Prerequisites](https://limited.veevavault.dev/ai/vault-ai-mcp/getting-started/prerequisites/), [API access tokens](https://platform.veevavault.help/en/lr/7239)
- PTC: [Using the MCP Server for the Windchill AI Assistant](https://support.ptc.com/help/windchill/ai_plugin/en/Windchill_Help_Center/document_vault/WCAIAssistAIPluginMCPServer.html)
- DeepWiki: [documentation](https://docs.devin.ai/work-with-devin/deepwiki-mcp)
