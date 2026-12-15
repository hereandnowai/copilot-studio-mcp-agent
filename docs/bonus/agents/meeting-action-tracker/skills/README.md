# Skills for Caramel AI Meeting Action Tracker

A skill is a routine the agent was trained on, like an office helper who always writes up a meeting in the same table. Each folder holds one `SKILL.md` file: a `name` and a `description` at the top, then the steps in plain English. The agent reads the description to decide when to use the skill.

**Add them one at a time:** open the agent, go to **Skills**, select the plus, choose **Upload a skill**, and pick one `SKILL.md` file from the folder you downloaded (for example `meeting-action-tracker/skills/extract-action-items/SKILL.md`). Repeat for each skill.

| Skill | When the agent uses it |
|---|---|
| [extract-action-items](extract-action-items/SKILL.md) | Someone asks for the action items, owners and due dates from a meeting. |
| [summarize-decisions](summarize-decisions/SKILL.md) | Someone asks what the team decided. |
| [list-open-actions-by-owner](list-open-actions-by-owner/SKILL.md) | Someone asks what is still open, or what one person has to do. |
| [draft-follow-up-email](draft-follow-up-email/SKILL.md) | Someone asks for a follow-up email. The agent only drafts it, and sends only after a clear yes. |

Each skill ends with a **Never** list. Those lines are as important as the steps: they stop the agent from guessing, deciding or sending.
