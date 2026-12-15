# Skills for Caramel AI Downtime and Scrap Analyzer

A skill is a routine the agent was trained on, like an analyst who knows exactly how to add up a logbook. Each folder holds one `SKILL.md` file: a `name` and a `description` at the top, then the steps in plain English. The agent reads the description to decide when a skill applies.

**Add them one at a time:** open the agent, go to **Skills**, select **Upload a skill**, and pick one `SKILL.md` file from the folder you copied (for example `downtime-and-scrap-analyzer/skills/total-losses-by-reason/SKILL.md`). Repeat for each skill.

| Skill | When the agent uses it |
|---|---|
| [total-losses-by-reason](total-losses-by-reason/SKILL.md) | Someone asks for total downtime minutes or scrap parts, by reason or in all. |
| [top-three-with-share](top-three-with-share/SKILL.md) | Someone asks for the biggest losses, or what share of downtime each reason has. |
| [compare-two-lines](compare-two-lines/SKILL.md) | Someone compares two lines, on downtime, scrap, reasons or weekly targets. |
| [suggest-a-check-not-a-fix](suggest-a-check-not-a-fix/SKILL.md) | Someone asks what to check or look into about a loss. The team still decides. |

Every skill has a section "What this skill must NOT do". That section is the safety rail: read it when you test.
