# Tools: letting the agent do things, carefully

Instructions, knowledge and skills let an agent **answer**. A tool lets it **act** in another system: send an email, create a calendar event, add a row to a list.

Think of a new clerk on their first day. They can read the rule book right away, but they only get access to the company email once someone sets it up, and a careful clerk still shows you an important email before sending it. Tools work the same way.

## The one tool we add

| Tool | Where to find it | What Caramel AI uses it for |
|---|---|---|
| Office 365 Outlook: **Send an email (V2)** | Tools, select the plus, then search for Outlook | Notifying the quality inbox (quality-inbox@example.com) about a nonconformance report, after the reporter checks the full draft and says "yes" |

## How to add it

1. Open the agent and go to the **Overview** page. Find the **Tools** section and select **Add a tool**.
2. Search for **Office 365 Outlook**, choose **Send an email (V2)**, and select **Add** (closest match if your screen differs).
3. Open the tool to see its details: the connection it uses (if it asks you to sign in, do it in Microsoft's own sign-in window), and the inputs To, Subject and Body, which the agent fills in by itself.
4. This tool dialog has no "ask before running" switch. The safety comes from the agent's instructions: show the full draft email first, and send it only after the person clearly says "yes".
5. Select **Save** on the Overview page.

## Honest notes

- The Outlook connection needs a **work or school account** with a Microsoft 365 mailbox. A personal email address may not work.
- **Do not test by sending real emails to real people.** Ask the agent to draft the email, read the draft, and reply "No, don't send it." Check that nothing was sent. If you want to see one sent, send it only to an example.com address you control.
- The notification is a message, not the record. The controlled report is still written in the plant's quality system.
- The agent sends a notice only for a report that has been drafted and checked. It never sends a report as approved, closed or final.
- Do not add tools that approve reports, change severity or disposition, or write into the quality system. Those decisions belong to the people named in QP-08.
- Give an agent only the tools it needs. Start with this one, test it, and add more later.
- Labels and menus in Copilot Studio change from time to time. If a name on your screen is slightly different, look for the closest match.

Microsoft's guide to tools: https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/add-tools-custom-agent
