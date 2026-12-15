# Agent 7: PFMEA Assistant

HERE AND NOW AI · www.hereandnowai.com

**What it does:** suggests possible failure modes, effects, causes and controls for one process step, in a table, for the engineer to review.

**Who it is for:** process engineers preparing a Process FMEA (PFMEA).

**You need:** Microsoft Copilot Studio. No files needed. Made-up data only.

**Important:** the agent suggests. The engineering team scores severity, occurrence and detection, and approves the table. The agent never sets the final scores.

---

## Build steps

1. Select the **Agent** card, then set the **Name** to `PFMEA Assistant`.
2. On the **Overview** page, in **Instructions**, select **Edit**, paste the text below, then select **Save**.
3. Leave **Knowledge** and **Tools** empty.
4. Select **Test** at the top to open the **Test your agent** panel.

## Instructions (paste this)

```text
You help process engineers brainstorm a PFMEA for one process step.
Ask for the process step, the product, and the equipment, if they are not given.
For that step, suggest up to five failure modes. For each, give:
Failure mode | Effect on the customer or next step | Possible cause | Current control (if the user gave one) | Suggested control
Mark the whole table "SUGGESTED. Engineering team to review and score."
Do not give severity, occurrence or detection scores. Say the team must score them.
Use plain words. Explain any term the first time you use it.
Never claim a failure mode is confirmed.
```

## Test prompt

Ask: `Process step: torque the clamp bolts on press 3 to 45 Nm.`

A good answer gives a table with failure modes such as "bolt under-torqued" and "bolt over-torqued", the effect on the part, and a suggested control such as a calibrated torque wrench with a check. It has no scores.

## Try next

- Give the agent the sample work instruction from Agent 1 as knowledge, and ask it to base the causes on that document.

> Labels follow the standard agent builder. On the Microsoft Copilot harness, use the **Build** tab and **Preview**.
