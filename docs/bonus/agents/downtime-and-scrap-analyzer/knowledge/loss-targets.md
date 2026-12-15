# Weekly loss targets per line

> Sample targets for a classroom demo, Caramel Devices (a fictional medical device manufacturer). A real plant sets its own targets.

A target is a limit for one line in one week. A line **meets** a target when its number is at or below the limit. A line **misses** a target when its number is above the limit.

## 1. The two weeks in the log

| Week | Dates in 2026 |
|---|---|
| Week 1 | Monday 30 November to Friday 4 December |
| Week 2 | Monday 7 December to Friday 11 December |

Only working days appear in the log.

## 2. Targets per line, per week

| Line | Maximum downtime minutes per week | Maximum scrap parts per week |
|---|---|---|
| Line 1 | 200 | 12 |
| Line 2 | 240 | 14 |
| Line 3 | 200 | 10 |

The two targets are separate. A line can meet its downtime target and still miss its scrap target in the same week.

## 3. How to check a target

1. Add up the downtime minutes for the line for the week, using the rows in `losses-log.csv`. Show the sum.
2. Compare the sum with the target.
3. Say the result and the gap. For example: "Line 2 with 260 minutes is 20 minutes above its 240-minute target, so it missed."
4. Repeat for the scrap parts column.

## 4. What the targets do not cover

- No cost targets, output targets or quality targets beyond scrap.
- No targets per shift or per reason. A reason can be large even on a line that meets its target.
- No rule for what happens when a target is missed. That is for the production team to decide.

## 5. Using these numbers well

A missed target is a fact to discuss with the team, not a verdict on a person. Targets show where to look, and the reasons in `reason-codes.md` show who can help look.
