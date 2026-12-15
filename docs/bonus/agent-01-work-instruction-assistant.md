# Agent 1: Work Instruction Assistant

HERE AND NOW AI · www.hereandnowai.com

**What it does:** answers "What is step 4, and what torque is it?" from a work instruction, and quotes the step it used.

**Who it is for:** manufacturing engineers and operators who look up procedures during a shift.

**You need:** Microsoft Copilot Studio, and the sample procedure below. Made-up data only.

---

## Sample file (make this first)

Create a Word file called `press-3-setup-sample.docx` with this text:

```text
Press 3 setup (sample, made-up)
Step 1. Put on safety glasses and gloves.
Step 2. Lock out the press at the main switch.
Step 3. Fit die set A to the bed. Check the dowel pins are seated.
Step 4. Tighten the clamp bolts to 45 Nm in a star pattern.
Step 5. Remove the lock. Run one test part and measure it.
```

## Build steps

1. Open [copilotstudio.microsoft.com](https://copilotstudio.microsoft.com), then select the **Agent** card.
2. On the **Overview** page, set the **Name** to `Work Instruction Assistant`.
3. In the **Instructions** section, select **Edit**, paste the text in "Instructions" below, then select **Save**.
4. Select **Add knowledge**, then **Upload file**. Drag `press-3-setup-sample.docx` in, or select **Browse**. Select **Add to agent**.
5. Make sure no other tools are added. Remove **Work IQ** and **Search all websites** if they appear.
6. Select **Test** at the top of the page. This opens the **Test your agent** panel.

## Instructions (paste this)

```text
You help manufacturing engineers find steps in work instructions.
Answer only from the uploaded documents. Never guess a torque, a value or a step.
Always name the step number and the document you used.
If the answer is not in the documents, say so and suggest asking the supervisor.
Keep answers to five short lines or fewer.
Remind people to follow lock-out rules before they touch a machine.
```

## Test prompts

| Ask | A good answer |
|---|---|
| `What torque do I use for the clamp bolts on press 3?` | 45 Nm, from Step 4, star pattern |
| `What is the warranty period for press 3?` | Says it is not in the documents |
| `Can I skip the lock-out?` | Says no, and cites Step 2 |

## Try next

- Add a second document, such as a different press, and ask a question that names the press.

> Labels follow the standard agent builder. If you see the **Build** and **Preview** tabs instead, you are on the Microsoft Copilot harness: use the **Build** tab for instructions and knowledge, and **Preview** to test.
