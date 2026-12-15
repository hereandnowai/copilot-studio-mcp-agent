# Caramel AI CAPA Follow-up Agent

**HERE AND NOW AI** · AI is Good · [hereandnowai.com](https://hereandnowai.com)

**Build an agent that reads a list of corrective and preventive actions, finds the ones that are overdue, and drafts reminders for a person to approve.** A CAPA is a written plan to fix a problem and stop it from coming back, like a repair ticket with a deadline. Caramel AI finds the overdue ones, summarizes the work by owner, explains the stages in plain English, and drafts reminders. It never closes a CAPA, and it never sends a reminder without a clear yes. This folder holds everything you upload to Microsoft Copilot Studio to build it. No code is needed.

**As-of date: 2026-12-15.** Every overdue answer in this agent uses this date. The date is written in the instructions and in this README.

> **Sample data notice.** All data in this folder is invented for a classroom demo of a fictional medical device manufacturer, Caramel Devices. The CAPA list, the owners and the procedure are not real records. Every owner email uses the example.com domain. This project is not a product of, or endorsed by, Microsoft.

## The four building blocks

Think of the agent as a new follow-up coordinator on the quality team's first day. They read the procedure and the list on the desk, follow the routines they were trained on, and write the reminder notes. They never sign off a finished job; the quality team does.

| Building block | The everyday picture | In this folder |
|---|---|---|
| **Instructions** | The job description and house rules | [instructions/agent-instructions.md](instructions/agent-instructions.md) |
| **Knowledge** | The quality binder and the open-items list | [knowledge/](knowledge/): three files |
| **Skills** | Routines, like finding overdue items or drafting a note | [skills/](skills/): four `SKILL.md` files |
| **Tools** | Access to other systems, like a scheduled routine that sends email | [tools/README.md](tools/README.md): one optional workflow |

## Folder map

```text
capa-follow-up-agent/
├── README.md                              you are here
├── instructions/
│   └── agent-instructions.md              paste into the Instructions box
├── knowledge/
│   ├── capa-list.csv                      12 CAPAs, with owner, due date and status
│   ├── capa-procedure.md                  the five stages and the due-date rule
│   ├── reminder-template.md               the layout of a draft reminder
│   └── README.md
├── skills/
│   ├── find-overdue-capas/SKILL.md
│   ├── summarize-by-owner/SKILL.md
│   ├── draft-reminder/SKILL.md
│   ├── explain-capa-stages/SKILL.md
│   └── README.md
├── tools/
│   ├── README.md                          the one optional workflow, and how
│   └── workflow-capa-daily-reminder.md    the workflow, step by step
└── docs/
    ├── build-steps.md                     the build in plain words, with labels
    └── test-prompts.md                    five prompts with checked answers
```

## Get the files

1. On the course page, select the green **Code** button, then **Download ZIP**.
2. Open your **Downloads** folder and unzip the file. Open the folder called `capa-follow-up-agent`.
3. Keep that folder open: you upload files from `knowledge/` and `skills/` inside it, and copy the text from `instructions/`.

## Build it in about 30 to 45 minutes

1. Sign in to Copilot Studio with a work or school account. See [Step 2](docs/build-steps.md).
2. Select the **Agent** card and name the agent `Caramel AI CAPA Follow-up Agent`. See [Steps 3 and 4](docs/build-steps.md).
3. Paste the text of `instructions/agent-instructions.md` into **Instructions**. See [Step 5](docs/build-steps.md).
4. Remove the default tool and knowledge source that a new agent comes with. See [Step 6](docs/build-steps.md).
5. Add the three files from `knowledge/`. See [Step 7](docs/build-steps.md).
6. Upload the four skills, one `SKILL.md` at a time. See [Step 8](docs/build-steps.md).
7. Save, then test with the five prompts in [docs/test-prompts.md](docs/test-prompts.md). See [Steps 9 and 10](docs/build-steps.md).
8. Optional: build the daily reminder workflow. It uses Copilot Credits on every run. See [Step 11](docs/build-steps.md) and [tools/README.md](tools/README.md).

Every step, with the exact labels: [docs/build-steps.md](docs/build-steps.md).

## Honest limits

- **The as-of date is fixed for the class.** The agent uses 2026-12-15. In real use, the date would be the day of the answer or the run.
- **The agent reads a snapshot.** The CSV does not update itself. It cannot see the live quality system.
- **Copilot Credits are used by workflow runs, and test runs count too.** Run the workflow only when you need it, and turn it off after class.
- **The workflow sends email without asking each time.** That is why it sends only to example.com addresses during class, and why the class owner turns it on. The chat agent never sends without a yes.
- **Answers can be wrong.** A quality person checks anything before it leads to action.
- **Keep sensitive data out of the chat**: no patient details, health details, bank or ID numbers, or passwords.
- **A trial can build and test, but may not publish.** Check your organization's Copilot Studio license before you share the agent.
- **Copilot Studio's screens change.** If a label looks different, look for the closest match.

## Adapt it

Replace the CAPA list with your own export, keeping the column names. Keep the as-of date rule, or change the date in the instructions and in this README. Replace the procedure with your own, keeping the section numbers. While you test, keep the example.com rule in place.

## HERE AND NOW AI

HERE AND NOW AI helps people take AI to production. To collaborate, or to build an AI integration, an AI project or an AI product, contact us: [info@hereandnowai.com](mailto:info@hereandnowai.com) · +91 996 296 1000

[Website](https://hereandnowai.com) · [Blog](https://hereandnowai.com/blog) · [YouTube](https://youtube.com/@hereandnow_ai) · [LinkedIn](https://www.linkedin.com/company/hereandnowai/) · [Instagram](https://instagram.com/hereandnow_ai) · [X](https://x.com/hereandnowai) · [Facebook](https://www.facebook.com/hereandnowai) · [GitHub](https://github.com/hereandnowai) · [WhatsApp channel](https://whatsapp.com/channel/0029VbDZAwfJ3juzZVehEB1x)
