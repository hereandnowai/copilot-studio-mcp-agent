# Knowledge: the logbook and reference sheets on the agent's desk

These three files are what Caramel AI Downtime and Scrap Analyzer reads before it answers. They are sample material for a classroom demo of a fictional medical device manufacturer, Caramel Devices.

> Sample data. All numbers are invented for the demo.

| File | Format | What it holds |
|---|---|---|
| `losses-log.csv` | Table (CSV) | 30 loss events from 30 November to 11 December 2026, on Line 1, Line 2 and Line 3. Columns: Date, Line, Reason, Downtime minutes, Scrap parts |
| `reason-codes.md` | Text | The six reasons, what each means, an everyday picture, and who owns it |
| `loss-targets.md` | Text | The two weeks, and the weekly targets for each line |

Every section in the text files has a number, so the agent can point to the exact part it used.

## How to add them

1. Open your agent in Copilot Studio.
2. Select **Add knowledge**.
3. Select **Upload file**, then choose the three files from the `knowledge` folder you copied.
4. Select **Add to agent**.
5. Wait until the upload message finishes and the three files appear under Knowledge before you test.

## Gaps on purpose

Some things a real team would want are **not** in these files, so you can check that the agent says so instead of guessing:

- the cost of a minute of downtime, or the cost of a scrap part
- machine sensor data or repair notes
- shift names, shift leads or operator names
- anything before 30 November 2026, or after 11 December 2026
- any line other than Line 1, Line 2 and Line 3, or any other plant
- the cause of an event beyond its one reason code
