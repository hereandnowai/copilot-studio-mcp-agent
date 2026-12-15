# Caramel AI Learning Quiz

**HERE AND NOW AI** · AI is Good · hereandnowai.com

**Learn how AI chatbots work and how to write a clear prompt, one question at a time.** This folder holds everything you upload to Microsoft Copilot Studio to build **Caramel AI Learning Quiz**: the instructions, two short learning texts written for adults who are new to AI, a quiz rulebook with five sample questions, four skills, and a note on why this agent has no tools. The agent asks one question, waits for your answer, explains any wrong answer with a new everyday example, and ends with your score out of five.

> Sample data notice: the learning texts and quiz questions in this folder were written for a classroom demo. They are simple explanations, not a complete course, and they are not an official reference for any product.

## The four building blocks

Think of the agent as a patient study partner who never gives the answer before you try.

| Building block | The everyday picture | In this folder |
|---|---|---|
| **Instructions** | The job description and house rules of a study partner | [instructions/agent-instructions.md](instructions/agent-instructions.md) |
| **Knowledge** | The two textbooks on the desk, plus the quiz rulebook | [knowledge/](knowledge/): two learning texts and the quiz rules |
| **Skills** | Routines, like asking one question and waiting for the answer | [skills/](skills/): four `SKILL.md` files |
| **Tools** | Access to other systems, like sending an email | None on purpose: [tools/README.md](tools/README.md) explains why |

## Folder map

```text
learning-quiz-agent/
├── README.md                      you are here
├── instructions/
│   └── agent-instructions.md      paste into the Instructions box
├── knowledge/
│   ├── how-ai-chatbots-work.md
│   ├── how-to-write-a-clear-prompt.md
│   ├── quiz-rules.md
│   └── README.md
├── skills/
│   ├── quiz-me/SKILL.md
│   ├── explain-a-wrong-answer/SKILL.md
│   ├── make-flashcards-from-a-text/SKILL.md
│   ├── progress-summary/SKILL.md
│   └── README.md
├── tools/
│   └── README.md                  why this agent has no tools
└── docs/
    ├── build-steps.md             the build in numbered steps
    └── test-prompts.md            five prompts, with checked answers
```

## Build it in about 20 to 30 minutes

1. Get the `learning-quiz-agent` folder from the course download and keep it open.
2. Sign in at [copilotstudio.microsoft.com](https://copilotstudio.microsoft.com) with a work or school account.
3. Select the **Agent** card and name the agent `Caramel AI Learning Quiz`.
4. Paste [instructions/agent-instructions.md](instructions/agent-instructions.md) into **Instructions**, then select **Save**.
5. Remove any default tool or knowledge source the new agent comes with.
6. Upload the three knowledge files (not the README) with **Add knowledge**.
7. Upload the four skills, one `SKILL.md` at a time, with **Upload a skill**.
8. Save, then test with the five prompts in [docs/test-prompts.md](docs/test-prompts.md).

Every step, with the exact labels, is in [docs/build-steps.md](docs/build-steps.md).

## Honest limits

- **A trial can build and test, but not publish.** To share the agent with a class, your organization needs the right Copilot Studio license. Check Microsoft's current terms.
- **The quiz only covers what is in the knowledge files.** Ask about anything else and the agent should say that the texts do not cover it.
- **Progress lasts only inside one chat.** The agent cannot keep scores from earlier chats. Write your score down if you want to keep it.
- **Answers can be wrong.** The learning texts are simple on purpose. Check important facts in a trusted source.
- **Copilot Studio's screens change from time to time.** If a label looks different, look for the closest match.

## Adapt it

Replace the two learning texts with your own short texts, keep the numbered sections, and rewrite the five sample questions in `quiz-rules.md` so each one points to a section. Then run the five test prompts again.

## HERE AND NOW AI

Website: [hereandnowai.com](https://hereandnowai.com) · Email: [info@hereandnowai.com](mailto:info@hereandnowai.com)
