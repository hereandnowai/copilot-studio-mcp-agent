# Skills for Caramel AI Nonconformance Report Drafter

A skill is a routine the agent was trained on, like a clerk who always asks one question at a time and always fills in the form exactly as it is printed. Each folder holds one `SKILL.md` file: a `name` and a `description` at the top, then the steps in plain English. The agent reads the description to decide when to use the skill.

**Add them one at a time:** open the agent, go to the **Skills** section, choose **Upload a skill**, and pick one `SKILL.md` file from the folder you unzipped (for example `nonconformance-report-drafter/skills/collect-facts-one-at-a-time/SKILL.md`). Repeat for each skill.

| Skill | When the agent uses it |
|---|---|
| [collect-facts-one-at-a-time](collect-facts-one-at-a-time/SKILL.md) | Someone reports a problem and wants a report started. The agent asks for what, where, when, how many, who found it, and shipped or not, one question per message. |
| [draft-report-in-template](draft-report-in-template/SKILL.md) | The facts are in. The agent writes the draft in the company layout, with the status DRAFT. |
| [suggest-severity-only](suggest-severity-only/SKILL.md) | A severity is needed. The agent suggests minor, major or critical from the table, and the quality engineer decides. |
| [summarize-containment](summarize-containment/SKILL.md) | The report needs the containment summarized: what was stopped, held or checked, and what is still open. |

Microsoft's guide to skills: https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/skills-add-existing
