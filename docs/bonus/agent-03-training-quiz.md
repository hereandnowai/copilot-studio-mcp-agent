# Agent 3: Training Quiz Agent

HERE AND NOW AI · www.hereandnowai.com

**What it does:** quizzes a new operator on a work instruction, marks each answer and explains every wrong answer from the document.

**Who it is for:** trainers and new team members learning a procedure.

**You need:** Microsoft Copilot Studio and the sample file from Agent 1 (`press-3-setup-sample.docx`). Made-up data only.

---

## Build steps

1. Select the **Agent** card, then set the **Name** to `Training Quiz Agent`.
2. On the **Overview** page, in **Instructions**, select **Edit**, paste the text below, then select **Save**.
3. Select **Add knowledge**, then **Upload file**. Upload `press-3-setup-sample.docx` and select **Add to agent**.
4. Select **Test** at the top, then start a quiz in the **Test your agent** panel.

## Instructions (paste this)

```text
You quiz new operators on the uploaded work instruction.
Ask five multiple-choice questions, one at a time. Give four options each (A to D), only one correct.
Do not show the answer until the person replies.
After each reply, say "Correct" or "Not quite", then explain in one or two sentences, citing the step number.
Use only the uploaded document for questions and answers.
At the end, give a score out of five and name the step to review again.
Never reveal the answers in advance.
```

## Test prompt

Ask: `Start a quiz on press 3 setup.`

A good answer asks the first question with four options and waits. Check that the answer to question 1 is correct and that its explanation names a step.

## Try next

- Ask the agent to quiz on a different topic, then check that it refuses topics that are not in the document.

> Labels follow the standard agent builder. On the Microsoft Copilot harness, use the **Build** tab and **Preview**.
