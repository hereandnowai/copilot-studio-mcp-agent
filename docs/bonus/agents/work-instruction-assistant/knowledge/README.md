# Knowledge: the work instructions on the bench

These four sample files are what Caramel AI Work Instruction Assistant reads before it answers. They are written for Caramel Devices, Plant A, as a classroom example.

> Sample documents for a classroom demo, for a fictional medical device manufacturer. They are not real work instructions. All numbers, limits and times are invented.

| File | Format | What it covers | Revision |
|---|---|---|---|
| `01_WI-PRESS-03_press-setup.md` | Markdown | Setting up Press P-4: PPE, lock-out, die set, torque, stroke, trial strokes | B |
| `02_WI-CMM-01_coordinate-measuring-inspection.md` | Markdown | Measuring housing HS-220 on the CMM, pass limits in a table, the pass rule | A |
| `03_WI-GOWN-02_cleanroom-gowning.md` | Markdown | The gowning order for Cleanroom Suite 2 and the fixed waiting times | A |
| `04_revision_history.csv` | CSV | What changed in each revision, the step numbers, the reason and who approved | all |

Every rule has a document number, a revision and a step number, so the agent can tell an operator exactly where an answer came from.

## How to add them

1. Open your agent in Copilot Studio and go to the **Overview** page.
2. In the **Knowledge** section, select **Add knowledge**, then **Upload file**.
3. Select the four files from the `knowledge` folder you unzipped (`work-instruction-assistant/knowledge/`).
4. Select **Add to agent**.
5. Wait until the upload message finishes and the four files appear under Knowledge before you test.

Copilot Studio accepts `.md` and `.csv` files. If a file is refused, check that it is saved as plain text in UTF-8 and try again. (Closest match if your screen differs.)

## Gaps on purpose

Some questions are **not** covered, so you can check that the agent says "Our work instructions don't cover that" instead of guessing. For example:

- Setup of Press P-2 or Press P-7, or the die bolts on any other press.
- Pass limits for other housings, such as HS-180, or CMM programs for other parts.
- The steps for leaving Cleanroom Suite 2 (the removal order).
- Electrical lock-out for control cabinets.
- Training records, sign-offs and who is qualified on which press.
- The full text of Revision A of WI-PRESS-03. Only its changes are in the revision history.
- Shift times, break times and overtime rules.
