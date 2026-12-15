# Caramel AI Machine Troubleshooting Assistant

**HERE AND NOW AI** · AI is Good · [hereandnowai.com](https://hereandnowai.com)

**Build an agent that helps a shop-floor team work out what to check on a broken machine, and knows when to call the maintenance lead.** Caramel AI reads a press manual excerpt, a breakdown log and a spare-parts list, names where each answer came from, and never clears a machine to restart. This folder holds everything you upload to Microsoft Copilot Studio to build it. No code is needed.

> **Sample data notice.** All data in this folder is invented for a classroom demo of a fictional medical device manufacturer, Caramel Devices. The press manual, the breakdown log and the spare-parts list are not real records, and every number in them is made up. This project is not a product of, or endorsed by, Microsoft.

## The four building blocks

Think of the agent as a new helper at the maintenance desk on the first day. They read the manual on the desk, follow the routines they were trained on, look things up in the logbook, and call the maintenance lead when a job is beyond them.

| Building block | The everyday picture | In this folder |
|---|---|---|
| **Instructions** | The job description and house rules | [instructions/agent-instructions.md](instructions/agent-instructions.md) |
| **Knowledge** | The manual, the logbook and the parts shelf on the desk | [knowledge/](knowledge/): three files |
| **Skills** | Routines, like checking the logbook for repeat faults | [skills/](skills/): four `SKILL.md` files |
| **Tools** | Access to other systems, like sending an email | [tools/README.md](tools/README.md): one optional Outlook action |

## Folder map

```text
machine-troubleshooting-assistant/
├── README.md                          you are here
├── instructions/
│   └── agent-instructions.md          paste into the Instructions box
├── knowledge/
│   ├── press-3-manual-excerpt.md      lock-out, fault table, restart rule
│   ├── breakdown-log.csv              20 breakdown tickets, Oct 1 to Dec 10, 2026
│   ├── spare-parts.csv                14 spare parts with stock and reorder level
│   └── README.md
├── skills/
│   ├── diagnose-from-symptom/SKILL.md
│   ├── check-breakdown-history/SKILL.md
│   ├── check-spare-parts/SKILL.md
│   ├── escalate-to-maintenance-lead/SKILL.md
│   └── README.md
├── tools/
│   └── README.md                      the one optional email tool, and how
└── docs/
    ├── build-steps.md                 the build in plain words, with labels
    └── test-prompts.md                five prompts with checked answers
```

## Get the files

1. On the course page, select the green **Code** button, then **Download ZIP**.
2. Open your **Downloads** folder and unzip the file. Open the folder called `machine-troubleshooting-assistant`.
3. Keep that folder open: you upload files from `knowledge/` and `skills/` inside it, and copy the text from `instructions/`.

## Build it in about 30 to 45 minutes

1. Sign in to Copilot Studio with a work or school account. See [Step 2](docs/build-steps.md).
2. Select the **Agent** card and name the agent `Caramel AI Machine Troubleshooting Assistant`. See [Steps 3 and 4](docs/build-steps.md).
3. Paste the text of `instructions/agent-instructions.md` into **Instructions**. See [Step 5](docs/build-steps.md).
4. Remove the default tool and knowledge source that a new agent comes with, so it answers only from these files. See [Step 6](docs/build-steps.md).
5. Add the three files from `knowledge/`. See [Step 7](docs/build-steps.md).
6. Upload the four skills, one `SKILL.md` at a time. See [Step 8](docs/build-steps.md).
7. Save, then test with the five prompts in [docs/test-prompts.md](docs/test-prompts.md). See [Steps 9 and 10](docs/build-steps.md).
8. Optional: add the Outlook email tool, used for drafts only. See [Step 11](docs/build-steps.md) and [tools/README.md](tools/README.md).

Every step, with the exact labels: [docs/build-steps.md](docs/build-steps.md).

## Honest limits

- **The agent knows only three files.** It cannot see the live machine, the live logbook or the real stock shelf. The numbers are a snapshot.
- **Answers can be wrong.** The agent names its source, but a maintenance person checks anything that touches safety or a repair.
- **The agent never decides.** It does not clear a press for restart, approve a repair or order a part. The maintenance lead decides.
- **Keep sensitive data out of the chat**: no operator names, health details, bank or ID numbers, or passwords.
- **A trial can build and test, but may not publish.** Check your organization's Copilot Studio license before you share the agent.
- **Copilot Studio's screens change.** If a label looks different, look for the closest match.

## Adapt it

Replace the manual with your own machine's manual and keep the section numbers. Replace the logbook and the parts list with your own exports, with the same column names. Change the names in the instructions, then run the five test prompts again.

## HERE AND NOW AI

HERE AND NOW AI helps people take AI to production. To collaborate, or to build an AI integration, an AI project or an AI product, contact us: [info@hereandnowai.com](mailto:info@hereandnowai.com) · +91 996 296 1000

[Website](https://hereandnowai.com) · [Blog](https://hereandnowai.com/blog) · [YouTube](https://youtube.com/@hereandnow_ai) · [LinkedIn](https://www.linkedin.com/company/hereandnowai/) · [Instagram](https://instagram.com/hereandnow_ai) · [X](https://x.com/hereandnowai) · [Facebook](https://www.facebook.com/hereandnowai) · [GitHub](https://github.com/hereandnowai) · [WhatsApp channel](https://whatsapp.com/channel/0029VbDZAwfJ3juzZVehEB1x)
