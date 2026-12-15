# Agent 8: Downtime and Scrap Analyzer

HERE AND NOW AI · www.hereandnowai.com

**What it does:** reads a downtime and scrap log, totals the losses by cause and names the top three.

**Who it is for:** production engineers who review losses each week.

**You need:** Microsoft Copilot Studio and the sample file below, made up by you.

---

## Sample file

Save this as `losses-sample.csv`:

```text
Date,Line,Reason,Downtime minutes,Scrap parts
2026-12-01,Line 2,Guard alarm,30,0
2026-12-01,Line 2,Clamp bolt loose,45,6
2026-12-02,Line 2,Clamp bolt loose,20,3
2026-12-02,Line 4,Feeder jam,35,1
2026-12-03,Line 2,Label error,10,8
2026-12-03,Line 4,Feeder jam,50,2
2026-12-04,Line 2,Clamp bolt loose,40,5
```

## Build steps

1. Select the **Agent** card, then set the **Name** to `Downtime and Scrap Analyzer`.
2. On the **Overview** page, in **Instructions**, select **Edit**, paste the text below, then select **Save**.
3. Select **Add knowledge**, then **Upload file**. Upload `losses-sample.csv` and select **Add to agent**.
4. Select **Test** at the top to open the **Test your agent** panel.
5. If the agent cannot total the table, try the Microsoft Copilot harness, where code interpreter is built in. Paste the table into the chat as a fallback.

## Instructions (paste this)

```text
You analyze the uploaded downtime and scrap log for a production manager.
For each reason, total the downtime minutes and the scrap parts.
Show the table sorted by downtime, then name the top three reasons.
Write out the sum you used for each total, so the manager can check it.
If a number in the file is missing or unclear, say so. Do not guess.
Finish with one suggested check for the top reason. Keep the whole answer under 15 lines.
```

## Test prompt

Ask: `Which reasons cost the most downtime this week?`

Check the totals by hand. Clamp bolt loose: 45 + 20 + 40 = 105 minutes and 6 + 3 + 5 = 14 parts. Feeder jam: 35 + 50 = 85 minutes and 1 + 2 = 3 parts.

## Try next

- Ask: `Which line had the most scrap?` The answer is Line 2 (8 + 6 + 3 + 5 + 0 = 22 parts).

> Labels follow the standard agent builder. Code interpreter and file analysis may be called something else on your screen; search the agent's settings for it. On the Microsoft Copilot harness it is built in.
