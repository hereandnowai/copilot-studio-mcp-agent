# Tools: why this agent needs none yet

Instructions, knowledge and skills let an agent **answer**. A tool lets it **act** in another system: send an email, open a record, add a row to a list.

Think of a new operator on their first day. They can read the binder at the bench right away. They should not get access to the records system or the machine controls until someone has trained them and set up the access properly. A careful assistant also does not touch a record that a person must sign.

## Why no tool is needed

Caramel AI Work Instruction Assistant only explains documents and compares revisions. Every answer it needs is already in the four knowledge files, so the build works without any connection. This keeps the first version simple, safe and easy to test.

## What a later tool could be

Only add a tool when there is a clear need. Some ideas, in order of safety:

1. **A read-only link to the controlled document system.** The agent would look up the current revision of a document instead of relying on the file you uploaded. Check that it can only read, never change.
2. **A question to the quality inbox.** For example, "Send a question about WI-CMM-01 step 9 to the quality team." This should work like the email tool in the nonconformance drafter folder: show the full draft first, and send it only after the person clearly says "yes".

Do not add a tool that approves a setup, releases a lot, edits a work instruction or writes into a quality or production record. Those decisions belong to trained people and controlled systems.

## Honest notes

- Start with no tools, test the agent, and add a tool only after the plant's quality team has agreed to it.
- Any connection needs an account with the right access, set up by your IT team. Sign in only in Microsoft's own sign-in window.
- Test with dummy data only. Never test with real batch numbers, real people or real records.
- Labels and menus in Copilot Studio change from time to time. If a name on your screen is slightly different, look for the closest match.

Microsoft's guide to tools: https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/add-tools-custom-agent
