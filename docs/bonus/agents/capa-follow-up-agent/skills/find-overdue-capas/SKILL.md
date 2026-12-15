---
name: find-overdue-capas
description: "Use when someone asks which CAPAs are overdue, late or past their due date, or asks for the open CAPAs as of a date. Uses capa-list.csv and the as-of date 2026-12-15, and shows that date in the answer."
---

# Find overdue CAPAs

1. State the as-of date first: "As of 2026-12-15". If the person asks for another date, use that date instead and say so.
2. Open capa-list.csv and check every row.
3. Apply the rule and write it in your answer: a CAPA is overdue when its status is Open and its due_date is before the as-of date.
4. A row due on the as-of date is due today. It is not overdue.
5. A row with the status Closed is never overdue, even if its due date has passed.
6. Make a table of the overdue CAPAs with these columns: capa_number, owner_email, action, due_date and "days late". Days late is the as-of date minus the due date. Sort the table by days late, most first.
7. Give the count against all open rows, for example "5 overdue out of 9 open".
8. Point to capa-procedure.md, Section 3.2, for the rule.

Must NOT:

- change the as-of date unless the person asks for another date
- count a Closed CAPA as overdue
- guess a due date for a row that has none
- close, reopen or edit a row, or change its status
- send a reminder from this skill; use draft-reminder for that
