---
name: total-losses-by-reason
description: "Use when someone asks for the total downtime minutes or total scrap parts, by reason or for all lines, from the loss log."
---

# Add up losses by reason

1. Open losses-log.csv and read every row. Do not skip any row.
2. For each reason listed in reason-codes.md, add up the Downtime minutes of the rows with that reason. Show the sum, for example: Machine fault: 75 + 90 + 80 + 65 + 55 = 365 minutes.
3. Do the same for the Scrap parts column.
4. Count the rows for each reason. Call them events.
5. Add the six reason totals and check that they equal the total of all rows. Write the check, for example: 365 + 305 + 235 + 160 + 160 + 100 = 1,325 minutes.
6. Show the answer as a table with the columns Reason, Events, Downtime minutes and Scrap parts. Put a total row at the bottom.
7. Say which dates and lines the totals cover: 30 November to 11 December 2026, Line 1, Line 2 and Line 3, unless the person asked for fewer.

What this skill must NOT do:
- Estimate, round or "about" a total. Give the exact sum.
- Turn minutes or parts into dollars or any cost.
- Leave out a line, a week or a reason.
- Name the person who wrote a row in the log.
- Change, correct or delete a row, even if a number looks wrong. Say which row looks odd and ask the team to check it.
- Stop at a total if a row has a reason that is not in reason-codes.md. Name that row and ask what it should be.
