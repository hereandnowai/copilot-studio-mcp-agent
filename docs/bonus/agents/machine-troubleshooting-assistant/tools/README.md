# Tools: one optional email action

Instructions, knowledge and skills let the agent **answer**. A tool lets it **act** in another system: send an email, for example. This agent may use one tool, and the tool is optional.

Think of a new maintenance helper on the first day. They can read the manual right away, but they get access to the company email only once someone sets it up. A careful helper also shows you the email before sending it. The tool works the same way.

## The one tool

| Tool | Where to find it | What the agent uses it for |
|---|---|---|
| Office 365 Outlook: **Send an email (V2)** | Tools, select **Add a tool**, then search for Outlook | Sending an escalation email to the maintenance lead, only after the person checks the draft and says yes |

## How to add it

1. Open the agent and go to **Tools**. A new agent built as in [the build steps](../docs/build-steps.md) shows this section empty.
2. Select **Add a tool**, search for **Office 365 Outlook**, choose **Send an email (V2)**, and select **Add**. (Closest match if your screen differs.)
3. Open the tool to check its connection and its inputs: To, Subject and Body. The agent fills these in itself. If the tool asks you to sign in, do it in Microsoft's own sign-in window only.
4. This dialog has no "ask before running" switch. The safety comes from the instructions: the agent shows the full draft, and sends only after a clear "yes".
5. Save the agent.

## The draft rule the agent follows

1. Build the email with the escalate-to-maintenance-lead skill.
2. Show the whole draft: To, Subject and Body, with the word "Draft" at the top.
3. Wait for a clear "yes".
4. On "yes", send once and report what the tool confirmed. On "no", or on anything unclear, send nothing.

## Honest notes

- The Outlook connection needs a **work or school account** with a Microsoft 365 mailbox. A personal address may not work.
- **Do not test by emailing real people.** In class, use the placeholder address, or your own address. Ask the agent to draft the email, read the draft, and answer "No, don't send it." Nothing should be sent.
- Keep personal data out of the email: no names of injured people, no health details.
- An email is not an emergency call. An unsafe press or an injured person goes to your site's emergency route first.
- Give an agent only the tools it needs. This one has one tool, on purpose.
- Copilot Studio menus change from time to time. If a name on your screen is slightly different, look for the closest match.

Microsoft's guide to tools: https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/add-tools-custom-agent
