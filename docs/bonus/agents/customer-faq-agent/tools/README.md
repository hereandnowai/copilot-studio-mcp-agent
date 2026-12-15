# Tools: none in class, one optional handoff

Instructions, knowledge and skills let an agent **answer**. A tool lets it **act** in another system: send an email, post a message to a team, or create a calendar event.

Think of a shop assistant on their first day. They can read the FAQ card right away, but they only get access to the staff inbox once someone sets it up, and a careful assistant still shows you a message before sending it. Tools work the same way.

## In class: no tools

The class build uses no tools. The assistant answers from the FAQ, the policies and the product list, and passes complaints on by writing a handoff note in the chat. The person reading the chat then contacts the shop.

## The optional handoff

If you want the handoff to reach the team automatically, you can add one of these tools. Labels may differ on your screen, so look for the closest match.

| Tool | Where to find it | What it does for Maple Coffee Roasters |
|---|---|---|
| Office 365 Outlook: **Send an email (V2)** | Tools, select **Add a tool**, then search for Outlook | Sends the handoff note or a reply to a shared staff inbox |
| Microsoft Teams: a channel message (closest match: **Post message in a chat or channel**) | Tools, select **Add a tool**, then search for Teams | Posts the handoff note in a staff channel |

## How to add one

1. Open the agent and go to **Tools**. A new agent built as in [the build steps](../docs/build-steps.md) shows this section empty.
2. Select **Add a tool**, search for the tool, and choose the action.
3. Select **Add**. The tool appears under **Tools**. If it asks you to sign in, do it in Microsoft's own sign-in window.
4. This tool dialog has no "ask before running" switch. The safety comes from the agent's instructions: show the full draft first, and send only after the person clearly says "yes".
5. Save the agent.

## Honest notes

- **Draft first, always.** A handoff message that goes to the wrong place, or a reply that promises a refund, can cost the shop money. Read every draft before you say yes.
- **Use a shared test inbox.** Do not send tests to real customers. Use a reserved address such as support@example.com, and check that nothing goes to real people.
- **Allergens stay with people.** The tool must never send a claim that a product is safe for an allergy.
- The Outlook connection needs a **work or school account** with a Microsoft 365 mailbox.
- Give an agent only the tools it needs. Start with none.
- Labels and menus in Copilot Studio change from time to time.

Microsoft's guide to tools: https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/add-tools-custom-agent
