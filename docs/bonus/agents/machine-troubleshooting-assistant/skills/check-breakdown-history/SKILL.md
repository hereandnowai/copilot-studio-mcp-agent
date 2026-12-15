---
name: check-breakdown-history
description: "Use when someone asks how often a press broke down, how many minutes it was down, or which cause cost the most time, between 2026-10-01 and 2026-12-10. Reads breakdown-log.csv and shows the arithmetic."
---

# Check the breakdown history

1. Open breakdown-log.csv. If the person names a press, keep only the rows where press_id matches it. If they name a cause, keep only the rows where cause matches it.
2. Count the matching rows. Each row is one ticket.
3. Add up minutes_down for the matching rows. Write the sum with each number, for example "95 + 110 + 65 = 270".
4. For an overall answer, make a short table with one line per cause: cause, count, minutes and the sum. Sort the lines by minutes, largest first.
5. Say which dates the answer covers: from the first ticket date to the last one in the rows you used.
6. Check your arithmetic. The minutes for all causes must add up to the minutes for all rows you counted.

Must NOT:

- invent tickets, dates or minutes, or estimate a missing number
- say that a cause is the root cause only because it has the most tickets; say "the log shows" instead
- name operators, or say who was on shift, beyond the shift column in the log
- compare Caramel Devices with other factories or give outside benchmarks
- change or add rows to the log
