# Caramel AI Work Instruction Assistant in Microsoft Copilot Studio

**HERE AND NOW AI** · AI is Good · [hereandnowai.com](https://hereandnowai.com)

**Build an assistant that reads a plant's work instructions, explains each step in plain words, and always names the step number and revision it used.** No code needed. This folder holds everything you upload to Microsoft Copilot Studio to build the **Caramel AI Work Instruction Assistant** for Caramel Devices, Plant A: the instructions, three sample work instructions, a revision history, four skills, and a note on tools.

> Sample data notice: all documents in this folder are invented for a classroom demo of a fictional medical device manufacturer, Caramel Devices. They are not real work instructions, and all numbers in them are invented. Do not use them on a real production line. This project is not a product of, or endorsed by, Microsoft.

## The four building blocks

Think of the agent as a new operator on their first day, with a binder of work instructions on the bench and a supervisor to ask.

| Building block | The everyday picture | In this folder |
|---|---|---|
| **Instructions** | Their job description and house rules | [instructions/agent-instructions.md](instructions/agent-instructions.md) |
| **Knowledge** | The binder of work instructions on the bench | [knowledge/](knowledge/): three work instructions and a revision history |
| **Skills** | Routines they were trained on, like explaining a step to a newcomer | [skills/](skills/): four `SKILL.md` files |
| **Tools** | Access to other systems, like the records system | [tools/README.md](tools/README.md): none needed yet |

## Folder map

```text
work-instruction-assistant/
├── README.md                          you are here
├── instructions/
│   └── agent-instructions.md          paste into the Instructions box
├── knowledge/
│   ├── 01_WI-PRESS-03_press-setup.md
│   ├── 02_WI-CMM-01_coordinate-measuring-inspection.md
│   ├── 03_WI-GOWN-02_cleanroom-gowning.md
│   ├── 04_revision_history.csv
│   └── README.md
├── skills/
│   ├── answer-from-work-instruction/SKILL.md
│   ├── explain-a-step-for-a-new-operator/SKILL.md
│   ├── check-safety-first/SKILL.md
│   ├── compare-two-revisions/SKILL.md
│   └── README.md
├── tools/
│   └── README.md                      why no tool is needed, and what a later one could be
└── docs/
    ├── build-steps.md                 the build in plain words
    └── test-prompts.md                five prompts to test your agent
```

## Build it in about 30 minutes

1. Sign in at [copilotstudio.microsoft.com](https://copilotstudio.microsoft.com) with a work or school account, and create an agent named `Caramel AI Work Instruction Assistant`. See [docs/build-steps.md](docs/build-steps.md), Part 2.
2. Paste [instructions/agent-instructions.md](instructions/agent-instructions.md) into the Instructions section. See [docs/build-steps.md](docs/build-steps.md), Part 3.
3. Remove the defaults the new agent comes with, so it answers only from these documents. See [docs/build-steps.md](docs/build-steps.md), Part 3.
4. Upload the four files from `knowledge/`. See [knowledge/README.md](knowledge/README.md).
5. Upload the four skills, one `SKILL.md` at a time. See [skills/README.md](skills/README.md).
6. Save, then test with the five prompts in [docs/test-prompts.md](docs/test-prompts.md).
7. Tools: none for this version. See [tools/README.md](tools/README.md).

Every step, with the labels to look for: [docs/build-steps.md](docs/build-steps.md).

## Honest limits

- **A trial can build and test, but not publish.** To share the agent with colleagues, your organization needs the right Copilot Studio license. Check Microsoft's current terms.
- **Answers can be wrong.** The agent is told to answer only from these documents and to name the step and revision. AI can still make mistakes, so check every number against the controlled copy in your plant's document system.
- **It only knows the revision you upload.** When a new revision is issued, replace the file and test again.
- **It never decides.** It does not approve a setup, release a lot or say a part passes. A trained supervisor or the quality team does.
- **It is a study aid, not a record.** It does not replace training, sign-offs or the controlled work instruction at the station.
- **Don't put real data in the chat**: no patient information, personal details, serial numbers of people, or passwords.
- Copilot Studio's screens change from time to time. If a label looks different, look for the closest match.

## Adapt it for your plant

Replace the files in `knowledge/` with your plant's controlled copies, keep the document number and revision in each title, change the company name in the instructions, and run the five test prompts again.

## HERE AND NOW AI

HERE AND NOW AI helps people take AI to production. To collaborate, or to build an AI integration, an AI project or an AI product, contact us: [info@hereandnowai.com](mailto:info@hereandnowai.com) · +91 996 296 1000

[Website](https://hereandnowai.com) · [Blog](https://hereandnowai.com/blog) · [YouTube](https://youtube.com/@hereandnow_ai) · [LinkedIn](https://www.linkedin.com/company/hereandnowai/) · [Instagram](https://instagram.com/hereandnow_ai) · [X](https://x.com/hereandnowai) · [Facebook](https://www.facebook.com/hereandnowai) · [GitHub](https://github.com/hereandnowai) · [WhatsApp channel](https://whatsapp.com/channel/0029VbDZAwfJ3juzZVehEB1x)
