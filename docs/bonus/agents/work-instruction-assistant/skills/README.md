# Skills for Caramel AI Work Instruction Assistant

A skill is a routine the agent was trained on, like an operator who knows exactly how to explain a step to a newcomer. Each folder holds one `SKILL.md` file: a `name` and a `description` at the top, then the steps in plain English. The agent reads the description to decide when to use the skill.

**Add them one at a time:** open the agent, go to the **Skills** section, choose **Upload a skill**, and pick one `SKILL.md` file from the folder you unzipped (for example `work-instruction-assistant/skills/answer-from-work-instruction/SKILL.md`). Repeat for each skill.

| Skill | When the agent uses it |
|---|---|
| [answer-from-work-instruction](answer-from-work-instruction/SKILL.md) | Someone asks what a work instruction says about a step, a value, a limit or a time. Every answer names the step and revision. |
| [explain-a-step-for-a-new-operator](explain-a-step-for-a-new-operator/SKILL.md) | A new operator asks what a step means or why it matters, and wants an everyday example. |
| [check-safety-first](check-safety-first/SKILL.md) | Before any machine or gowning task, and whenever someone asks about lock-out, PPE or safety. |
| [compare-two-revisions](compare-two-revisions/SKILL.md) | Someone asks what changed between two revisions of a document. |

Microsoft's guide to skills: https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/skills-add-existing
