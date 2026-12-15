# Skills for Caramel AI

A skill is a routine the agent was trained on, like a maintenance helper who knows exactly how to read a logbook. Each folder holds one `SKILL.md` file: a `name` and a `description` at the top, then the steps in plain English. The agent reads the description to decide when to use the skill.

**Add them one at a time:** open the agent, go to **Skills**, select the plus, choose **Upload a skill**, and pick one `SKILL.md` file from the folder you unzipped (for example, `machine-troubleshooting-assistant/skills/diagnose-from-symptom/SKILL.md`). Repeat for each skill.

| Skill | When the agent uses it |
|---|---|
| [diagnose-from-symptom](diagnose-from-symptom/SKILL.md) | Someone describes a fault on Press 3 and asks what to check. |
| [check-breakdown-history](check-breakdown-history/SKILL.md) | Someone asks how often a press broke down, or how many minutes a cause cost. |
| [check-spare-parts](check-spare-parts/SKILL.md) | Someone asks whether a part is in stock or which parts need reordering. |
| [escalate-to-maintenance-lead](escalate-to-maintenance-lead/SKILL.md) | The fault is not in the documents, is not on Press 3, or needs a licensed person. |

Microsoft's guide to skills: https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/skills-add-existing
