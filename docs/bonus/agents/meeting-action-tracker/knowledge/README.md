# Knowledge: the meeting binder on the agent's desk

These three files are what Caramel AI Meeting Action Tracker reads before it answers. They are invented sample material for a classroom demo.

> Sample material for a classroom demo. The team, names, emails and decisions are invented. The email domain example.com is reserved for examples.

| File | Format | What it covers |
|---|---|---|
| `meeting-notes-team-maple.md` | Markdown | Two weekly meetings in December 2026: attendance, decisions, actions, updates and totals, with numbered items |
| `team-roster.csv` | CSV | Five team members: row number, name, role and an example email address |
| `action-item-rules.md` | Markdown | How to write an action (verb, owner, due date), what counts as a decision, and the Open or Done status |

Every item has a number (for example D1.2 or A8), so the agent can show exactly where its answer came from.

## How to add them

1. Open the agent in Copilot Studio and go to the **Overview** page.
2. Select **Add knowledge**, then choose **Upload file**.
3. Go to the `meeting-action-tracker/knowledge` folder you downloaded and select the three files above. Do not upload this README.
4. Select **Add to agent**.
5. Wait until the upload message finishes and the three files appear under Knowledge, before you test.

## Gaps on purpose

These topics are not in the knowledge, so you can check that the agent says "the notes don't cover that" instead of guessing:

- a budget for the January planning day
- any meeting after December 8, 2026
- the names of people outside Team Maple
- who approves the printing contract
