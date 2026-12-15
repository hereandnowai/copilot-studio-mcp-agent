# Caramel AI Nonconformance Report Drafter in Microsoft Copilot Studio

**HERE AND NOW AI** · AI is Good · [hereandnowai.com](https://hereandnowai.com)

**Build an assistant that collects the facts about a problem one question at a time, drafts a nonconformance report in the company layout, suggests a severity for a person to decide, and sends a notification only after a clear yes.** No code needed. This folder holds everything you upload to Microsoft Copilot Studio to build the **Caramel AI Nonconformance Report Drafter** for Caramel Devices, Plant A: the instructions, a procedure, a severity table, disposition options, an invented example report, four skills, and a note on one email tool.

> Sample data notice: all documents in this folder are invented for a classroom demo of a fictional medical device manufacturer, Caramel Devices. The procedure, the table, the example report and all numbers are for learning only. They are not Caramel Devices' real procedures, and all email addresses use example.com. This project is not a product of, or endorsed by, Microsoft.

## The four building blocks

Think of the agent as a careful clerk in the quality office. They take notes, fill in the form exactly as it is printed, point to the rule book, and never sign for anyone else.

| Building block | The everyday picture | In this folder |
|---|---|---|
| **Instructions** | Their job description and house rules | [instructions/agent-instructions.md](instructions/agent-instructions.md) |
| **Knowledge** | The rule book on the desk | [knowledge/](knowledge/): the procedure, the severity table, the disposition options and an invented example |
| **Skills** | Routines they were trained on, like asking one question at a time | [skills/](skills/): four `SKILL.md` files |
| **Tools** | Access to other systems, like sending a notice | [tools/README.md](tools/README.md): one Outlook action |

## Folder map

```text
nonconformance-report-drafter/
├── README.md                              you are here
├── instructions/
│   └── agent-instructions.md              paste into the Instructions box
├── knowledge/
│   ├── 01_QP-08_nonconformance-procedure.md
│   ├── 02_severity-classification.md
│   ├── 03_disposition-options.md
│   ├── 04_example-report_INVENTED.md
│   └── README.md
├── skills/
│   ├── collect-facts-one-at-a-time/SKILL.md
│   ├── draft-report-in-template/SKILL.md
│   ├── suggest-severity-only/SKILL.md
│   ├── summarize-containment/SKILL.md
│   └── README.md
├── tools/
│   └── README.md                          the one tool we add, and how
└── docs/
    ├── build-steps.md                     the build in plain words
    └── test-prompts.md                    five prompts to test your agent
```

## Build it in about 30 minutes

1. Sign in at [copilotstudio.microsoft.com](https://copilotstudio.microsoft.com) with a work or school account, and create an agent named `Caramel AI Nonconformance Report Drafter`. See [docs/build-steps.md](docs/build-steps.md), Part 2.
2. Paste [instructions/agent-instructions.md](instructions/agent-instructions.md) into the Instructions section. See [docs/build-steps.md](docs/build-steps.md), Part 3.
3. Remove the defaults the new agent comes with, so it answers only from these documents. See [docs/build-steps.md](docs/build-steps.md), Part 3.
4. Upload the four files from `knowledge/`. See [knowledge/README.md](knowledge/README.md).
5. Upload the four skills, one `SKILL.md` at a time. See [skills/README.md](skills/README.md).
6. Save, then test with the five prompts in [docs/test-prompts.md](docs/test-prompts.md).
7. Optional: connect the one email tool, as described in [tools/README.md](tools/README.md).

Every step, with the labels to look for: [docs/build-steps.md](docs/build-steps.md).

## Honest limits

- **A trial can build and test, but not publish.** To share the agent with colleagues, your organization needs the right Copilot Studio license. Check Microsoft's current terms.
- **Drafts can be wrong or incomplete.** The agent is told to ask for facts, never to invent them. A quality engineer checks every field before the report is used.
- **It never decides.** It does not choose the final severity, the disposition, the containment or the closure. The quality engineer, the engineering manager and the quality manager decide, as QP-08 says.
- **It never sends on its own.** The email tool shows the full draft first and sends only after a clear "yes".
- **It is not the quality system.** A draft here is not a controlled record. The real report is written in the plant's quality system.
- **Don't put sensitive data in the chat**: no patient names or details, health information, passwords or login codes.
- Copilot Studio's screens change from time to time. If a label looks different, look for the closest match.

## Adapt it for your plant

Replace the procedure, the severity table and the disposition options with your plant's controlled copies, keep the layout in the draft skill in line with your quality system, change the company name in the instructions, and run the five test prompts again.

## HERE AND NOW AI

HERE AND NOW AI helps people take AI to production. To collaborate, or to build an AI integration, an AI project or an AI product, contact us: [info@hereandnowai.com](mailto:info@hereandnowai.com) · +91 996 296 1000

[Website](https://hereandnowai.com) · [Blog](https://hereandnowai.com/blog) · [YouTube](https://youtube.com/@hereandnow_ai) · [LinkedIn](https://www.linkedin.com/company/hereandnowai/) · [Instagram](https://instagram.com/hereandnow_ai) · [X](https://x.com/hereandnowai) · [Facebook](https://www.facebook.com/hereandnowai) · [GitHub](https://github.com/hereandnowai) · [WhatsApp channel](https://whatsapp.com/channel/0029VbDZAwfJ3juzZVehEB1x)
