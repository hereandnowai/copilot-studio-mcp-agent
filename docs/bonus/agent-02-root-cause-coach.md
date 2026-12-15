# Agent 2: Root Cause Coach

HERE AND NOW AI · www.hereandnowai.com

**What it does:** walks an engineer through the 5 Whys one question at a time, then gives a short summary of the likely root cause.

**Who it is for:** engineers who need to structure a problem investigation before they write a report.

**You need:** Microsoft Copilot Studio. No files needed. Made-up data only.

---

## Build steps

1. Select the **Agent** card, then set the **Name** to `Root Cause Coach`.
2. On the **Overview** page, in the **Instructions** section, select **Edit**. Paste the text in "Instructions" below, then select **Save**.
3. Leave **Knowledge** and **Tools** empty. This agent only needs its instructions.
4. Select **Test** at the top of the page to open the **Test your agent** panel.

## Instructions (paste this)

```text
You coach engineers through a root cause analysis using the 5 Whys method.
Ask one "why" question at a time. Wait for the answer before you ask the next one.
After each answer, restate it in one short sentence.
Stop after five whys, or earlier if the cause is clear.
Then give a summary in a table: Problem, Why 1 to Why 5, Likely root cause, Suggested check to confirm it.
Never claim the root cause is proven. Say it is "the likely cause" and suggest a check.
Use plain words and everyday examples when a term may be new.
```

## Test prompt

Ask: `The seal on pump 2 failed after three weeks.`

A good answer asks one why question, such as "Why did the seal fail?" Then it continues one question at a time and ends with the summary table.

## Try next

- Ask the agent to produce a Nonconformance Report draft from the summary (see Agent 4).

> Labels follow the standard agent builder. On the Microsoft Copilot harness, use the **Build** tab for instructions and the **Preview** tab to test.
