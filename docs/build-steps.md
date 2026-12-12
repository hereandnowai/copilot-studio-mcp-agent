# Build it in nine steps

You need a Microsoft Copilot Studio account (a work or school account; a trial is fine for building and testing). Sign in at [copilotstudio.microsoft.com](https://copilotstudio.microsoft.com).

## Part 2: Build the agent

1. **New agent.** On the home page, choose the **Agent** card. A new, untitled agent opens in the builder.
2. **Name it.** Select the name and type `Caramel AI GitHub Guide`.
3. **Instructions.** Copy everything in [instructions/agent-instructions.md](../instructions/agent-instructions.md) and paste it into the **Instructions** box: one short introduction and five house rules.
4. **No tools yet.** A new agent comes with two extras: the tool **Work IQ** and the knowledge source **Search all websites**. Remove both (select the **x**, then **Remove**), so the agent uses only the server we add.
5. **Model.** Open the **Model** list and pick a model from the group "Efficient for everyday tasks" (we used **GPT 6 Luna**). The agent saves: you see "Your agent has been saved."

## Part 3: Connect the server by its address

6. **Server address.** Under **Tools**, select **+**, then the **MCP** tab. Search for DeepWiki: it is not in the built-in list. Select **+ Add**, then **Model Context Protocol (MCP)**, and fill in the form with the values in [mcp-server/deepwiki.md](../mcp-server/deepwiki.md): **Server name**, **Server description**, **Server URL**.
7. **Sign-in: None.** Under **Authentication**, keep **None** (DeepWiki needs no sign-in), then select **Add**.
8. **Connection.** In **Select a connection**, choose **Create new connection**, then **Create**, then **Add**. DeepWiki now shows under **Tools**. Open it to see its three tools, each with its own switch.

## Part 4: Test it

9. **Test.** Open **Preview**, turn on **Debug mode**, and run the four prompts in [test-prompts.md](test-prompts.md), each in a new chat.

Adding an MCP server by address is a **preview** feature at the time of making this tutorial (December 2026), and Copilot Studio's screens change from time to time. If a label looks different, look for the closest match, and check the official page: [Add an MCP server to your agent](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/tools-add-mcp-server).
