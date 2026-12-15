# Skills for Caramel AI

A skill is a routine the agent was trained on, like a follow-up coordinator who knows exactly how to find the overdue items on a list. Each folder holds one `SKILL.md` file: a `name` and a `description` at the top, then the steps in plain English. The agent reads the description to decide when to use the skill.

**Add them one at a time:** open the agent, go to **Skills**, select the plus, choose **Upload a skill**, and pick one `SKILL.md` file from the folder you unzipped (for example, `capa-follow-up-agent/skills/find-overdue-capas/SKILL.md`). Repeat for each skill.

| Skill | When the agent uses it |
|---|---|
| [find-overdue-capas](find-overdue-capas/SKILL.md) | Someone asks which CAPAs are overdue, or what is past its due date. |
| [summarize-by-owner](summarize-by-owner/SKILL.md) | Someone asks for the CAPAs of each owner, or who has the most open work. |
| [draft-reminder](draft-reminder/SKILL.md) | Someone asks for a reminder to a CAPA owner. The skill drafts only. |
| [explain-capa-stages](explain-capa-stages/SKILL.md) | Someone is new to CAPAs and asks what the stages or the due dates mean. |

Microsoft's guide to skills: https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/skills-add-existing
