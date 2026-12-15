# Knowledge: what the agent can read

These three files are what Caramel AI reads before it answers. They are sample files for a classroom demo, invented for the fictional Caramel Devices.

| File | Format | What it holds |
|---|---|---|
| `capa-list.csv` | CSV | 12 CAPAs with capa_number, owner_email, action, risk, opened_date, due_date, stage, status and a short last_note |
| `capa-procedure.md` | Markdown | The five stages, the due-date rule and who does what |
| `reminder-template.md` | Markdown | The layout of a draft reminder email, and the rules for every reminder |

The procedure's sections are numbered (for example, Section 3.2), so the agent can say exactly where an answer came from. The CSV has no section numbers. The agent cites it by capa_number instead.

The list has no as-of date. The agent uses **2026-12-15**, which is written in its instructions and in the README of this folder.

## How to add them

1. Open your agent in Copilot Studio and go to **Knowledge**.
2. Select **Add knowledge**, then **Upload file**.
3. Go to the `capa-follow-up-agent/knowledge/` folder you unzipped and select all three files.
4. Select **Add to agent**.
5. Wait until the upload message finishes and the three files appear under Knowledge before you test.

Copilot Studio accepts `.md`, `.txt` and `.csv` files, which is why this folder uses them.

## Gaps on purpose

Some everyday questions are **not** covered, so you can check that the agent says "the documents don't cover that" instead of guessing. For example:

- spending limits and who approves a CAPA's cost
- the full CAPA form and the root-cause method
- regulatory deadlines outside this sample
- training records for people not on the list
- the quality team's members and their calendars
- the holiday calendar and how it changes due dates
