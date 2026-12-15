# Tools: one scheduled workflow

Instructions, knowledge and skills let the agent **answer**. A tool lets it **act** in another system. For this agent, the one tool is a **workflow**: a routine that runs on a schedule, without anyone in the chat, and can send an email.

Think of a building's night watchman. They walk the same round at the same time every day and write down what they see. They do not decide what to fix. This workflow does the daily round of overdue CAPAs and sends each owner one reminder. It does not decide anything either.

## The one tool

| Tool | Where to find it | What it is for |
|---|---|---|
| Copilot Studio workflow **CAPA Daily Reminder** | **Workflows** in the left menu, then **New workflow** | Once a day, finds Open CAPAs that are past their due date and sends one reminder email to each owner. In class, only to example.com addresses. |

The full steps are in [workflow-capa-daily-reminder.md](workflow-capa-daily-reminder.md).

## How to add it

1. Open the agent's builder and go to **Workflows** in the left menu.
2. Select **New workflow**, and name it `CAPA Daily Reminder`. (Closest match if your screen differs.)
3. Build the steps from [workflow-capa-daily-reminder.md](workflow-capa-daily-reminder.md).
4. Select **Save**, then run it once with **Test**.
5. If you want the agent to see the workflow as a tool, select **Add a tool** on the agent and look for `CAPA Daily Reminder`. (Closest match if your screen differs.) Most classes only need the workflow to run on its schedule.
6. Turn the workflow off when the class ends.

## Honest notes

- **Each run uses Copilot Credits, and test runs count too.** Run the workflow only the times you need. Check **Activity** after each run to see what it did.
- **The workflow sends email without asking each time.** The chat agent never does that. The workflow therefore has two safety checks: it takes only Open CAPAs that are past due, and it sends only to addresses ending in example.com during class.
- **The workflow needs the CAPA list in a table it can read.** Your class setup decides where that table lives. The workflow expects the same column names as `knowledge/capa-list.csv`. The steps name the Excel and Outlook actions the way they appear in the workflow editor; if your screen differs, use the closest match.
- **The Outlook connection needs a work or school account** with a Microsoft 365 mailbox.
- **A trial may not allow workflows or publishing.** Check your organization's Copilot Studio license.
- Give an agent only the tools it needs. This agent has one tool, on purpose.

Microsoft's guide to tools: https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/add-tools-custom-agent
