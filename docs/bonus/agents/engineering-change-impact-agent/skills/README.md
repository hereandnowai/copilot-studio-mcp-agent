# Skills for Caramel AI Engineering Change Impact Agent

A skill is a routine the agent was trained on, like an assistant who knows exactly how to build a checklist before a change meeting. Each folder holds one `SKILL.md` file: a `name` and a `description` at the top, then the steps in plain English. The agent reads the description to decide when a skill applies.

**Add them one at a time:** open the agent, go to **Skills**, select **Upload a skill**, and pick one `SKILL.md` file from the folder you copied (for example `engineering-change-impact-agent/skills/list-affected-documents/SKILL.md`). Repeat for each skill.

| Skill | When the agent uses it |
|---|---|
| [list-affected-documents](list-affected-documents/SKILL.md) | Someone asks which documents are tagged to a part number. |
| [check-training-needs](check-training-needs/SKILL.md) | Someone asks who must be trained on documents, or which roles a change needs. |
| [build-impact-checklist](build-impact-checklist/SKILL.md) | Someone asks for an impact checklist or draft for the change board. |
| [flag-validation-need](flag-validation-need/SKILL.md) | Someone asks whether a change needs re-validation. The quality team still decides. |

Every skill has a section "What this skill must NOT do". That section is the safety rail: read it when you test.
