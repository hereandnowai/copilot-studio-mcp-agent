# Skills for Caramel AI Learning Quiz

A skill is a routine the agent was trained on, like a study partner who always asks one question and waits. Each folder holds one `SKILL.md` file: a `name` and a `description` at the top, then the steps in plain English. The agent reads the description to decide when to use the skill.

**Add them one at a time:** open the agent, go to **Skills**, select the plus, choose **Upload a skill**, and pick one `SKILL.md` file from the folder you downloaded (for example `learning-quiz-agent/skills/quiz-me/SKILL.md`). Repeat for each skill.

| Skill | When the agent uses it |
|---|---|
| [quiz-me](quiz-me/SKILL.md) | The person asks to be quizzed. One question at a time, and the agent waits for each answer. |
| [explain-a-wrong-answer](explain-a-wrong-answer/SKILL.md) | An answer is wrong, or the person does not understand why. |
| [make-flashcards-from-a-text](make-flashcards-from-a-text/SKILL.md) | The person asks for ten flashcards from one of the learning texts. |
| [progress-summary](progress-summary/SKILL.md) | The person asks for their score and what to review, in the current chat. |

Each skill ends with a **Never** list. Those lines stop the agent from giving away answers, inventing facts or claiming scores it cannot remember.
