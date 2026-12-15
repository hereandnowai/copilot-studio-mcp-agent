# Tools: none required for this agent

Instructions, knowledge and skills let an agent **answer**. A tool lets it **act** or **work on a file in a new way**, for example by sending an email or running a calculation.

This agent needs **no tool** to work. The loss log is small, and the skills show every sum, so you can check each one by hand.

## Why you might still want one

A language model is not a calculator. It can read a table and still add a number wrong, especially when there are 30 rows and six reasons. If the agent's sums do not match the checked answers in [test-prompts.md](../docs/test-prompts.md), you have two options:

1. **Keep it simple.** Check the sums yourself and ask the agent to show each row it used. Good for a classroom demo.
2. **Add a calculation or file-analysis option**, if your Copilot Studio tenant offers one. Look in the **Tools** section for **Add a tool**, then search for a word such as "code interpreter" or "file analysis" (closest match if your screen differs). Add only the option you need, then test it again.

## Optional: a chart

A bar chart of downtime by reason would help the team see the top causes at a glance. A chart option is **optional**. If your tenant offers one, add it only after the sums are right. Otherwise, skip it: the table in the answer does the same job.

## How to add a tool, if you choose one

1. Open the agent and go to **Tools**.
2. Select **Add a tool** and search for the option (closest match if your screen differs).
3. Select it and choose **Add**. Read what inputs it asks for.
4. Save the agent and test again with the five prompts.

## Honest notes

- **Do not connect real production systems** for this classroom demo. Work only with the sample log.
- **More tools means more risk.** Give an agent only the tools it needs, and test each one.
- Labels in Copilot Studio change from time to time. If a name on your screen is different, look for the closest match.
