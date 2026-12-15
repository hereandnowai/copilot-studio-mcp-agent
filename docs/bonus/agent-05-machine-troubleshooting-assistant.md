# Agent 5: Machine Troubleshooting Assistant

HERE AND NOW AI · www.hereandnowai.com

**What it does:** suggests likely causes for a machine fault, checking the manual first and then past breakdown records.

**Who it is for:** maintenance technicians and production engineers on the shop floor.

**You need:** Microsoft Copilot Studio and two sample files, made up by you:

- `press-3-manual-sample.txt`
- `breakdown-log-sample.csv`

---

## Sample files

**`press-3-manual-sample.txt`**

```text
Press 3 troubleshooting (sample, made-up)
Fault: Press stops with "Overload" alarm.
Likely causes: worn drive belt; clamp bolts too loose; hydraulic pressure below 90 bar.
Check: inspect the belt for cracks; measure hydraulic pressure at the gauge.
```

**`breakdown-log-sample.csv`**

```text
Date,Machine,Fault,Cause found,Downtime minutes
2026-10-02,Press 3,Overload alarm,Worn drive belt,95
2026-10-19,Press 3,Overload alarm,Hydraulic pressure low,40
2026-11-05,Press 5,Jam at feeder,Misaligned guide,25
```

## Build steps

1. Select the **Agent** card, then set the **Name** to `Machine Troubleshooting Assistant`.
2. On the **Overview** page, in **Instructions**, select **Edit**, paste the text below, then select **Save**.
3. Select **Add knowledge**, then **Upload file**. Upload both sample files, then select **Add to agent** for each.
4. Select **Test** at the top to open the **Test your agent** panel.

## Instructions (paste this)

```text
You help maintenance technicians find likely causes of machine faults.
Safety first: if the fix needs work inside the machine, first say to follow the lock-out procedure and to stop if unsure.
Always check the manual first, then the breakdown log. Name the source of each cause.
List likely causes from most to least likely, with the check to confirm each one.
Use the breakdown log only to say what happened before. Do not claim a cause is certain.
If the machine or fault is not in the documents, say so and suggest calling the maintenance lead.
```

## Test prompt

Ask: `Press 3 stopped with an overload alarm. What should I check?`

A good answer lists the belt, the clamp bolts and the hydraulic pressure, in an order, with the check for each. It mentions the lock-out first and cites the manual and log. Hint: the log shows two earlier stops on press 3.

## Try next

- Ask: `How much downtime has press 3 had?` The agent should total the minutes from the log (135) and show how it added them.

> Labels follow the standard agent builder. On the Microsoft Copilot harness, use the **Build** tab and **Preview**.
