# Knowledge: the document list, the training list and the procedure

These three files are what Caramel AI Engineering Change Impact Agent reads before it answers. They are sample material for a classroom demo of a fictional medical device manufacturer, Caramel Devices.

> Sample data. All part numbers, document numbers and roles are invented for the demo.

| File | Format | What it holds |
|---|---|---|
| `document-register.csv` | Table (CSV) | 12 documents: document number, title, related part, current revision, owner role |
| `training-matrix.csv` | Table (CSV) | For each document, the roles that must be trained, and whether sign-off is needed |
| `change-procedure.md` | Text | The nine steps of a change request, the roles, the three approval levels and the four checks |

Every section in the procedure has a number, so the agent can point to the exact part it used.

## How to add them

1. Open your agent in Copilot Studio.
2. Select **Add knowledge**.
3. Select **Upload file**, then choose the three files from the `knowledge` folder you copied.
4. Select **Add to agent**.
5. Wait until the upload message finishes and the three files appear under Knowledge before you test.

## Gaps on purpose

Some things a real change needs are **not** in these files, so you can check that the agent says so instead of guessing:

- training records: who has finished training, and when
- a supplier list: which outside supplier makes or supplies which part
- the current status of each document in the live document system
- the real test results or a re-validation plan
- change requests other than the sample ECR-26-014
- part numbers that are not in the register, such as the cover part of another product
- regulatory filings and their deadlines
