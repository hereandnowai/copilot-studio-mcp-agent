# Skills for Caramel AI Research Papers Assistant

A skill is a routine the agent was trained on, like a research assistant who knows exactly how to compare two papers. Each folder holds one `SKILL.md` file: a `name` and a `description` at the top, then the steps in plain English. The agent reads the description to decide when to use the skill.

**Add them one at a time:** open the agent, go to **Skills**, select **Upload a skill**, and pick one `SKILL.md` file from the folder you unzipped (for example `ai-research-papers-assistant/skills/summarize-one-paper/SKILL.md`). Repeat for each skill. (Labels are the closest match if your screen differs.)

| Skill | When the agent uses it |
|---|---|
| [summarize-one-paper](summarize-one-paper/SKILL.md) | A learner asks what one paper is about, by title or arXiv ID. |
| [compare-two-papers](compare-two-papers/SKILL.md) | A learner wants to compare two papers, or asks which one is better. |
| [explain-a-term-with-example](explain-a-term-with-example/SKILL.md) | A learner asks what a term such as benchmark or world model means. |
| [find-papers-on-a-topic](find-papers-on-a-topic/SKILL.md) | A learner asks which papers cover a subject, or wants a reading list. |

Each skill has a "never" list. Read it before you change a skill, because those lines keep the agent honest about what a paper says.

Microsoft's guide to skills: https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/skills-add-existing
