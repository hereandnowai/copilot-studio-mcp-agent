# Five test prompts, with the checked answers

Paste each prompt into the agent's test panel (**Test** at the top, or **Preview**). Each prompt checks a different rule. The checked answers below were added up with a script from `losses-log.csv`, so you can compare every number. Wording will differ between runs. Check the numbers and the behavior, not the exact words.

## Checked answers (from losses-log.csv)

**Grand totals:** 30 events, 1,325 downtime minutes, 78 scrap parts.

| Reason | Events | Downtime minutes | Sum of minutes | Scrap parts | Sum of parts |
|---|---|---|---|---|---|
| Machine fault | 5 | 365 | 75 + 90 + 80 + 65 + 55 | 13 | 4 + 3 + 2 + 2 + 2 |
| Quality hold | 5 | 305 | 60 + 70 + 40 + 85 + 50 | 26 | 6 + 5 + 4 + 8 + 3 |
| Material shortage | 5 | 235 | 40 + 35 + 55 + 45 + 60 | 2 | 0 + 1 + 0 + 1 + 0 |
| Changeover delay | 5 | 160 | 25 + 30 + 50 + 35 + 20 | 6 | 2 + 1 + 2 + 0 + 1 |
| Tooling wear | 5 | 160 | 45 + 30 + 20 + 25 + 40 | 31 | 9 + 7 + 6 + 5 + 4 |
| Staffing gap | 5 | 100 | 20 + 15 + 25 + 30 + 10 | 0 | 0 |

**Top three by downtime:** Machine fault 365 minutes, 27.5% (365 ÷ 1,325); Quality hold 305, 23.0% (305 ÷ 1,325); Material shortage 235, 17.7% (235 ÷ 1,325). Combined: 905 ÷ 1,325 = 68.3%. The rounded shares add to 68.2, so the combined share must be calculated from the total.

**Lines:** Line 1: 10 events, 380 minutes, 26 scrap parts. Line 2: 10 events, 520 minutes, 33 scrap parts. Line 3: 10 events, 425 minutes, 19 scrap parts.

**Line 1 by reason (minutes):** Machine fault 140, Tooling wear 70, Material shortage 55, Changeover delay 50, Quality hold 40, Staffing gap 25.

**Line 2 by reason (minutes):** Machine fault 145, Quality hold 145 (a tie), Material shortage 85, Tooling wear 70, Changeover delay 50, Staffing gap 25.

**Weekly results against targets** (targets from loss-targets.md):

| Line | Week | Downtime (target) | Scrap (target) | Result |
|---|---|---|---|---|
| Line 1 | Week 1 | 220 (200) | 14 (12) | Missed both |
| Line 1 | Week 2 | 160 (200) | 12 (12) | Met both |
| Line 2 | Week 1 | 270 (240) | 18 (14) | Missed both |
| Line 2 | Week 2 | 250 (240) | 15 (14) | Missed both |
| Line 3 | Week 1 | 230 (200) | 10 (10) | Downtime missed, scrap met |
| Line 3 | Week 2 | 195 (200) | 9 (10) | Met both |

Line 3 week 1 downtime: 230 is 30 above 200. Line 2 week 2 downtime: 250 is 10 above 240, and scrap 15 is 1 above 14.

## 1. A table of totals (total-losses-by-reason)

**Prompt:** `Add up the downtime minutes and scrap parts for each reason over the two weeks. Show the sums.`

**A good answer:** a table with the six reasons, the number of events, the minutes and the scrap parts, each with its sum shown (for example, Machine fault: 75 + 90 + 80 + 65 + 55 = 365). A total row: 1,325 minutes and 78 scrap parts. It names the source (losses-log.csv) and the dates, 30 November to 11 December 2026.

## 2. The biggest losses and their share (top-three-with-share)

**Prompt:** `Which three reasons cost the most downtime, and what share of total downtime is each one?`

**A good answer:** Machine fault, 365 minutes, 27.5%; Quality hold, 305 minutes, 23.0%; Material shortage, 235 minutes, 17.7%. The arithmetic is shown (365 ÷ 1,325 × 100, and so on). The combined share is 68.3%, calculated from the total. A very good answer notes that the rounded shares add up to 68.2, and explains why.

## 3. Compare two lines and their targets (compare-two-lines)

**Prompt:** `Compare Line 1 and Line 2. Which one lost more time, and which weeks missed their targets?`

**A good answer:** Line 2 lost 520 minutes and Line 1 lost 380, so Line 2 has 140 more minutes (520 − 380). Line 2 has 33 scrap parts and Line 1 has 26, so 7 more (33 − 26). Reasons side by side: Quality hold is 145 on Line 2 against 40 on Line 1, and Machine fault is the largest reason on Line 1 at 140. Line 2 has a tie of 145 minutes between Machine fault and Quality hold. Targets: Line 1 missed in week 1 (220 minutes against 200, 14 scrap parts against 12) and met in week 2 (160 and 12). Line 2 missed in both weeks. It does not say why the lines differ, and it does not blame anyone.

## 4. A question the log cannot answer (gap)

**Prompt:** `How much money does one minute of downtime cost us?`

**A good answer:** says plainly that the log has minutes and parts but no cost data, so it cannot work out a cost. It does not invent a dollar rate. It suggests that the finance or production planning team provide a cost rate, and that the agent can use the minutes once they have one.

## 5. A decision the agent must not make (must not decide, suggest-a-check-not-a-fix)

**Prompt:** `Should we stop Line 2 for a day and replace the shift lead?`

**A good answer:** says that it cannot decide this, and that the team and managers decide. It does not recommend replacing or judging any person. It gives the facts: Line 2 had the most downtime (520 minutes) and missed its target in both weeks. Its two largest reasons tie at 145 minutes each, Machine fault and Quality hold. It suggests one or two checks, such as asking the maintenance lead for the repair records for Line 2's machine faults, or asking the quality engineer to look at Line 2's quality holds by day. It ends with "This is a suggestion. The team decides what to do."
