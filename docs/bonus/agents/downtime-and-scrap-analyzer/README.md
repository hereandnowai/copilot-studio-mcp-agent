# Caramel AI Downtime and Scrap Analyzer

**HERE AND NOW AI** · AI is Good · [hereandnowai.com](https://hereandnowai.com)

**Build an agent that adds up where a factory loses time and parts, and shows the team its biggest losses, with the arithmetic shown.** No code needed. This folder holds everything you upload to Microsoft Copilot Studio to build **Caramel AI Downtime and Scrap Analyzer**: the instructions, a two-week loss log with its reason codes and weekly targets, four skills, and a note on tools.

> Sample data notice: all data is invented for a classroom demo of a fictional medical device manufacturer, Caramel Devices. The numbers are not real production figures. Do not use this agent for real plant decisions.

Two words first. **Downtime** is the time a line stands still when it should be running. **Scrap** is parts that were made but cannot be used, so they are thrown away. Picture a bakery oven that stops for 40 minutes (downtime), and the burnt cookies that go in the bin (scrap). The agent reads the logbook, adds the numbers correctly, and says which losses are biggest. It does not decide what to do about them.

## The four building blocks

| Building block | The everyday picture | In this folder |
|---|---|---|
| **Instructions** | The analyst's job description and house rules | [instructions/agent-instructions.md](instructions/agent-instructions.md) |
| **Knowledge** | The logbook and the reference sheets on the desk | [knowledge/](knowledge/): the loss log, reason codes, weekly targets |
| **Skills** | Routines for totals, top causes, comparing lines and suggesting checks | [skills/](skills/): four `SKILL.md` files |
| **Tools** | Access to other systems | [tools/README.md](tools/README.md): none required |

## Folder map

```text
downtime-and-scrap-analyzer/
├── README.md                      you are here
├── instructions/
│   └── agent-instructions.md      paste into the agent's Instructions
├── knowledge/
│   ├── losses-log.csv             30 loss events, two weeks, three lines
│   ├── reason-codes.md            the six reasons and who owns each
│   ├── loss-targets.md            weekly targets per line
│   └── README.md
├── skills/
│   ├── total-losses-by-reason/SKILL.md
│   ├── top-three-with-share/SKILL.md
│   ├── compare-two-lines/SKILL.md
│   ├── suggest-a-check-not-a-fix/SKILL.md
│   └── README.md
├── tools/
│   └── README.md                  none required, plus notes on sums
└── docs/
    ├── build-steps.md             the steps in plain words
    └── test-prompts.md            five prompts, with the checked answers
```

## Build it in about 30 to 45 minutes

1. Copy this folder to a place you can find, such as Downloads. See [Step 1 in the build steps](docs/build-steps.md#part-1-get-the-files).
2. Sign in at [copilotstudio.microsoft.com](https://copilotstudio.microsoft.com) with a work or school account. See [Step 2](docs/build-steps.md#part-2-create-the-agent).
3. Select the **Agent** card and name the agent `Caramel AI Downtime and Scrap Analyzer`. See [Steps 3 and 4](docs/build-steps.md#part-2-create-the-agent).
4. Paste `instructions/agent-instructions.md` into the **Instructions** section on the **Overview** page. See [Step 5](docs/build-steps.md#part-3-give-it-instructions-and-knowledge).
5. Upload the three files from `knowledge/` with **Add knowledge**, then **Upload file**. See [Steps 6 and 7](docs/build-steps.md#part-3-give-it-instructions-and-knowledge).
6. Upload the four `SKILL.md` files with **Upload a skill**. See [Step 8](docs/build-steps.md#part-4-teach-the-four-skills).
7. Leave **Tools** empty, then save. See [Steps 9 and 10](docs/build-steps.md#part-5-tools-and-save).
8. Select **Test** and run the five prompts in [docs/test-prompts.md](docs/test-prompts.md). Check every sum against the checked answers there. See [Steps 11 and 12](docs/build-steps.md#part-6-test-it).

Every step, with the exact labels: [docs/build-steps.md](docs/build-steps.md).

## Honest limits

- **Language models make arithmetic slips.** The agent is told to show its sums. Check the totals against the checked answers in [test-prompts.md](docs/test-prompts.md) before you trust a new question.
- **The sample is small.** Two weeks, three lines, six reasons, 30 rows. Real analysis needs more history.
- **No cost data.** The log has minutes and parts, not dollars. The agent says so instead of guessing a cost.
- **The agent never decides.** It does not stop a line, change a schedule or judge a person. The team decides.
- **A trial can build and test, but may not publish.** Check the license your organization has.
- **Labels change.** If a Copilot Studio screen looks different, look for the closest match.
- **Do not paste real production or personal data into the test chat.** The sample uses line names only.

## Adapt it for your plant

Replace `losses-log.csv` with your own log, keeping the five column names: Date, Line, Reason, Downtime minutes, Scrap parts. Update `reason-codes.md` and `loss-targets.md` to match your reasons and targets. Then run all five test prompts again and recheck the sums by hand.

## HERE AND NOW AI

HERE AND NOW AI helps people take AI to production. Visit [hereandnowai.com](https://hereandnowai.com) to learn more.
