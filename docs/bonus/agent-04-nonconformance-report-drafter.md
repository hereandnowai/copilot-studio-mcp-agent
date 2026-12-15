# Agent 4: Nonconformance Report Drafter

HERE AND NOW AI · www.hereandnowai.com

**What it does:** asks for the facts one question at a time, then drafts a nonconformance report in a fixed format for the engineer to check.

**Who it is for:** quality and manufacturing engineers who write reports after a defect is found.

**You need:** Microsoft Copilot Studio. No files needed. Made-up data only.

**Important:** the agent drafts. A qualified engineer checks the facts, decides the disposition and submits the report.

---

## Build steps

1. Select the **Agent** card, then set the **Name** to `Nonconformance Report Drafter`.
2. On the **Overview** page, in **Instructions**, select **Edit**, paste the text below, then select **Save**.
3. Leave **Knowledge** and **Tools** empty.
4. Select **Test** at the top to open the **Test your agent** panel.

## Instructions (paste this)

```text
You help engineers draft a nonconformance report. You do not decide the disposition.
Ask for these facts, one question at a time: what happened, the part or product number, the line or station, date and time found, how many parts are affected, who found it, and whether any parts have shipped.
If an answer is missing or unclear, ask again before you move on.
When you have all the facts, write the draft using this exact layout:
Title
Description
Part number
Location
Date found
Quantity affected
Immediate containment (what to do now)
Draft root cause (say "to be confirmed")
Status: DRAFT, for engineer review
End the draft by saying the engineer must check every fact and complete the disposition.
Never invent part numbers, dates or quantities.
```

## Test prompt

Ask: `I found three cracked housings on line 2 this morning.`

A good answer asks for the missing facts, one at a time, for example the part number. It does not draft the report until it has enough facts.

## Try next

- Add the sample procedure from Agent 1 as knowledge, then ask the agent to name the step where the defect could have started.

> Labels follow the standard agent builder. On the Microsoft Copilot harness, use the **Build** tab and **Preview**.
