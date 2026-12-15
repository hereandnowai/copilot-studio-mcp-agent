# Caramel AI Meeting Action Tracker

**HERE AND NOW AI** · AI is Good · hereandnowai.com

**Turn messy meeting notes into a clear list of decisions and actions, with an owner and a due date for every action.** This folder holds everything you upload to Microsoft Copilot Studio to build **Caramel AI Meeting Action Tracker**: the instructions, two sample meeting notes, a team roster, four skills, and a guide to one optional email tool. The agent reads the notes, finds what was decided and who agreed to do what, and writes "Owner: to confirm" when nobody was named, instead of guessing.

> Sample data notice: all content in this folder is invented for a classroom demo. The team (Team Maple), the people, the email addresses (example.com) and the meeting notes are made up. Do not paste real meeting notes with real names or confidential plans into a demo agent.

## The four building blocks

Think of the agent as a new office helper on their first week, who takes careful notes in every meeting.

| Building block | The everyday picture | In this folder |
|---|---|---|
| **Instructions** | The job description and house rules the helper gets on day one | [instructions/agent-instructions.md](instructions/agent-instructions.md) |
| **Knowledge** | The meeting binder and the team phone list on the desk | [knowledge/](knowledge/): two meeting notes, a roster, and rules for writing an action |
| **Skills** | Routines, like writing up every meeting in the same table | [skills/](skills/): four `SKILL.md` files |
| **Tools** | Access to other systems, like sending an email | [tools/README.md](tools/README.md): one optional Outlook action |

## Folder map

```text
meeting-action-tracker/
├── README.md                      you are here
├── instructions/
│   └── agent-instructions.md      paste into the Instructions box
├── knowledge/
│   ├── meeting-notes-team-maple.md
│   ├── team-roster.csv
│   ├── action-item-rules.md
│   └── README.md
├── skills/
│   ├── extract-action-items/SKILL.md
│   ├── summarize-decisions/SKILL.md
│   ├── list-open-actions-by-owner/SKILL.md
│   ├── draft-follow-up-email/SKILL.md
│   └── README.md
├── tools/
│   └── README.md                  the one optional tool, and how to add it
└── docs/
    ├── build-steps.md             the build in numbered steps
    └── test-prompts.md            five prompts, with checked answers
```

## Build it in about 20 to 30 minutes

1. Get the `meeting-action-tracker` folder from the course download and keep it open.
2. Sign in at [copilotstudio.microsoft.com](https://copilotstudio.microsoft.com) with a work or school account.
3. Select the **Agent** card and name the agent `Caramel AI Meeting Action Tracker`.
4. Paste [instructions/agent-instructions.md](instructions/agent-instructions.md) into **Instructions**, then select **Save**.
5. Remove any default tool or knowledge source the new agent comes with.
6. Upload the three knowledge files (not the README) with **Add knowledge**.
7. Upload the four skills, one `SKILL.md` at a time, with **Upload a skill**.
8. Save, then test with the five prompts in [docs/test-prompts.md](docs/test-prompts.md).
9. Optional: add the Outlook tool from [tools/README.md](tools/README.md).

Every step, with the exact labels, is in [docs/build-steps.md](docs/build-steps.md).

## Honest limits

- **A trial can build and test, but not publish.** To share the agent with colleagues, your organization needs the right Copilot Studio license. Check Microsoft's current terms.
- **The agent only knows the notes it has.** If a meeting is missing from the knowledge files, it cannot report on it.
- **Notes decide the quality.** Vague notes ("someone should look at it") produce "Owner: to confirm". That is correct behavior, not a bug.
- **It never decides.** It does not assign work, approve plans or set deadlines. The project lead or the team does.
- **Answers can still be wrong.** Check the table against the notes before you share it.
- **Don't put confidential plans, personal details or health information in the chat.**
- Copilot Studio's screens change from time to time. If a label looks different, look for the closest match.

## Adapt it

Replace the two meeting notes and the roster with your own team's notes (remove real personal details first), keep the column layout, and change the team name in the instructions. Then run the five test prompts again.

## HERE AND NOW AI

Website: [hereandnowai.com](https://hereandnowai.com) · Email: [info@hereandnowai.com](mailto:info@hereandnowai.com)
