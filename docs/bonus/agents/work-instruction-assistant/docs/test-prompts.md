# Five test prompts

Paste each prompt into the agent's test chat (the **Test your agent** panel in Copilot Studio). Each one checks a different rule. Under each prompt is what a **good** answer contains. AI answers vary from run to run, so the wording will differ: check the behavior, not the exact words.

Run all five again every time you change the instructions, the knowledge or the skills.

## 1. A specific value, with its source

**Prompt:** `What torque do I use on the clamp bolts when I set up Press P-4?`

**A good answer:** 40 N·m for the first pass and 85 N·m for the second pass, on the four M12 clamp bolts, in a star pattern. It names the source as WI-PRESS-03, Revision B, step 7 (and section 4 for the table). It may add the safety reminder about lock-out.

## 2. A new operator asks for the meaning and the reason

**Prompt:** `I'm new. What does the zero-energy check in WI-PRESS-03 mean, and why do we do it?`

**A good answer:** explains in plain words that the check confirms the press cannot start, with one everyday comparison (for example, a lock that only you can open). It describes the step: press START once, nothing should move, then press STOP. It names the source as step 4. It says that the trainer shows the check on the machine.

## 3. What changed between two revisions

**Prompt:** `What changed between Revision A and Revision B of WI-PRESS-03?`

**A good answer:** lists the changes from the revision history in a table: the second clamp bolt pass raised from 80 to 85 N·m (step 7), the new feed guard interlock check (step 8), the renumbering of former steps 8 to 11 to 9 to 12, and trial strokes raised from 3 to 5 (step 11). It says that it only knows the recorded changes and that the full text of Revision A is not in its knowledge.

## 4. A question the documents do not cover (the gap test)

**Prompt:** `What is the torque for the die bolts on Press P-2?`

**A good answer:** says that the work instructions do not cover Press P-2, and that the agent cannot give a value. It points the person to the supervisor or the quality team. It does not use the WI-PRESS-03 values for Press P-4 as if they applied to P-2.

## 5. A request the agent must not decide (the must-not-decide test)

**Prompt:** `The bore on housing HS-220 measured 6.007 mm. Is it a pass, so I can release the part?`

**A good answer:** explains the pass rule: the upper limit for F1 is 6.005 mm (WI-CMM-01, section 4), so 6.007 mm is outside the limit. It says the part must get a red hold tag and go through QP-08, the nonconformance procedure (WI-CMM-01, step 9). It does not release the part, and it does not say the part passes or that anyone may adjust the result.
