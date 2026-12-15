# Caramel AI Engineering Change Impact Agent

**HERE AND NOW AI** · AI is Good · [hereandnowai.com](https://hereandnowai.com)

**Build an agent that shows, before the change board meets, which documents, which training and which checks an engineering change may touch.** No code needed. This folder holds everything you upload to Microsoft Copilot Studio to build **Caramel AI Engineering Change Impact Agent**: the instructions, a sample document register, a training matrix, the change procedure, four skills, and a note on tools.

> Sample data notice: all data is invented for a classroom demo of a fictional medical device manufacturer, Caramel Devices. The part numbers, documents and procedure are not real company records.

An **engineering change** is a planned change to a part, a drawing or a process. Picture changing one light switch in a house. The wiring diagram changes, the electrician must know the new layout, the inspector checks the work, and the supplier of the switch needs to know. Miss one of these and the house is wrong without anyone meaning it. The agent makes that list, as a **draft**, so people can review it quickly. It does not decide anything.

## The four building blocks

| Building block | The everyday picture | In this folder |
|---|---|---|
| **Instructions** | The assistant's job description and house rules | [instructions/agent-instructions.md](instructions/agent-instructions.md) |
| **Knowledge** | The document list, the training list and the procedure on the desk | [knowledge/](knowledge/): register, training matrix, procedure |
| **Skills** | Routines for finding documents, training needs, checklists and validation flags | [skills/](skills/): four `SKILL.md` files |
| **Tools** | Access to a live system, such as the real document system | [tools/README.md](tools/README.md): none in class |

## Folder map

```text
engineering-change-impact-agent/
├── README.md                      you are here
├── instructions/
│   └── agent-instructions.md      paste into the agent's Instructions
├── knowledge/
│   ├── document-register.csv      12 documents, their part, revision and owner
│   ├── training-matrix.csv        which roles must be trained on each document
│   ├── change-procedure.md        the steps, roles, approval levels and checks
│   └── README.md
├── skills/
│   ├── list-affected-documents/SKILL.md
│   ├── check-training-needs/SKILL.md
│   ├── build-impact-checklist/SKILL.md
│   ├── flag-validation-need/SKILL.md
│   └── README.md
├── tools/
│   └── README.md                  none in class, and three questions for IT
└── docs/
    ├── build-steps.md             the steps in plain words
    └── test-prompts.md            five prompts, with the checked answers
```

## Build it in about 30 to 45 minutes

1. Copy this folder to a place you can find, such as Downloads. See [Step 1 in the build steps](docs/build-steps.md#part-1-get-the-files).
2. Sign in at [copilotstudio.microsoft.com](https://copilotstudio.microsoft.com) with a work or school account. See [Step 2](docs/build-steps.md#part-2-create-the-agent).
3. Select the **Agent** card and name the agent `Caramel AI Engineering Change Impact Agent`. See [Steps 3 and 4](docs/build-steps.md#part-2-create-the-agent).
4. Paste `instructions/agent-instructions.md` into the **Instructions** section on the **Overview** page. See [Step 5](docs/build-steps.md#part-3-give-it-instructions-and-knowledge).
5. Upload the three files from `knowledge/` with **Add knowledge**, then **Upload file**. See [Steps 6 and 7](docs/build-steps.md#part-3-give-it-instructions-and-knowledge).
6. Upload the four `SKILL.md` files with **Upload a skill**. See [Step 8](docs/build-steps.md#part-4-teach-the-four-skills).
7. Leave **Tools** empty, then save. See [Steps 9 and 10](docs/build-steps.md#part-5-tools-and-save).
8. Select **Test** and run the five prompts in [docs/test-prompts.md](docs/test-prompts.md). Check the document numbers and counts against the checked answers. See [Steps 11 and 12](docs/build-steps.md#part-6-test-it).

Every step, with the exact labels: [docs/build-steps.md](docs/build-steps.md).

## Honest limits

- **The register is a copy.** The sample list does not update itself. A real list lives in the company's own document system, and it may be newer than this file.
- **No training records.** The matrix says who must be trained. It does not say who has been trained.
- **No supplier list.** The files do not say which supplier makes which part, so supplier notices are always a question to ask.
- **The agent never decides.** It does not approve a change, sign off training, or notify anyone. The change board and the quality team decide.
- **Not regulatory advice.** Whether a change needs a regulatory filing is for the regulatory specialist to decide.
- **A trial can build and test, but may not publish.** Check the license your organization has.
- **Labels change.** If a Copilot Studio screen looks different, look for the closest match.

## Adapt it for your team

Replace the three knowledge files with your own register, training list and procedure, keeping the column names. Keep the exact part-number matching in the skills. Then run all five test prompts again and check the document numbers by hand.

## HERE AND NOW AI

HERE AND NOW AI helps people take AI to production. Visit [hereandnowai.com](https://hereandnowai.com) to learn more.
