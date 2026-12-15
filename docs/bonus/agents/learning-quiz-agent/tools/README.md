# Tools: none, on purpose

Instructions, knowledge and skills let an agent **answer**. A tool lets it **act** in another system, such as sending an email or booking a calendar event.

## Why this agent has no tools

A quiz needs only three things: the learning texts, the quiz rules, and the chat itself. A tool would add no learning value, and every extra tool is one more place where something can go wrong, for example a message sent by mistake.

So the build leaves the **Tools** section empty. In [the build steps](../docs/build-steps.md), step 6 asks you to remove any default tool the new agent comes with, so the agent answers only from its own lessons.

## If you want to add one later

A common idea is to send a quiz score to a teacher by email. If you try it:

1. Open the agent, go to **Tools**, select **Add a tool**, and choose a tool such as Office 365 Outlook: **Send an email (V2)**. Labels may differ on your screen, so look for the closest match.
2. Make sure the instructions say: show the full message first, and send it only after the person clearly says "yes".
3. Test with a draft only. Do not send scores to real people while you learn.
4. Give the agent only the tool it needs, and nothing more.

## Honest notes

- Copilot Studio's tool labels and menus change from time to time.
- A tool needs a work or school account for most Microsoft connections. Check the connection before you rely on it.
