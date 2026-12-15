# Tools: letting the agent do things, carefully

Instructions, knowledge and skills let an agent **answer**. A tool lets it **act** in another system: send an email, create a calendar event, add a row to a list.

Think of an office helper on their first week. They can read the meeting binder right away, but they only get access to the company email once someone sets it up, and a careful helper still shows you an email before sending it. Tools work the same way.

This agent works fine without any tool. The tool below is optional.

## The one optional tool

| Tool | Where to find it | What Caramel AI Meeting Action Tracker uses it for |
|---|---|---|
| Office 365 Outlook: **Send an email (V2)** | Tools, select the plus, then search for Outlook | Sending a follow-up email to the team, after the draft is checked and the person says "yes" |

## How to add it

1. Open the agent and go to **Tools**. A new agent built as in [the build steps](../docs/build-steps.md) shows this section empty.
2. Select **Add a tool**, search for **Office 365 Outlook**, and choose **Send an email (V2)**.
3. Select **Add**. The tool appears under **Tools**. Open it to see its details: the connection it uses (if it asks you to sign in, do it in Microsoft's own sign-in window), and the inputs To, Subject and Body, which the agent fills in by itself.
4. This tool dialog has no "ask before running" switch. The safety comes from the agent's instructions: show the full draft email first, and send only after the person clearly says "yes".
5. Save the agent.

## Honest notes

- The Outlook connection needs a **work or school account** with a Microsoft 365 mailbox. A personal email address may not work.
- **Do not test by sending real emails to real people.** Ask the agent to draft the email, read the draft, and answer "no, don't send it". Check that nothing was sent.
- Give an agent only the tools it needs. Start with none, and add this one only when the team wants it.
- Labels and menus in Copilot Studio change from time to time. If a name on your screen is slightly different, look for the closest match.

Microsoft's guide to tools: https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/add-tools-custom-agent
