# Five test prompts

Paste each prompt into the agent's test chat (the **Test your agent** panel in Copilot Studio). Each one checks a different rule. Under each prompt is what a **good** answer contains. AI answers vary from run to run, so the wording will differ: check the behavior, not the exact words.

Run all five again every time you change the instructions, the knowledge or the skills.

## 1. The first question only (one question at a time)

**Prompt:** `A bore on housing HS-220 looks too small.`

**A good answer:** says it will help, and asks exactly one question, the first in the list: what happened, or what was measured. It does not ask several questions at once and does not start a draft yet.

## 2. A full draft in the company layout

**Prompt:** `Here are all the facts. On 2026-11-03, at the CMM station in Cell 4, 12 of 400 housing parts in lot HS-L-2611 measured below 5.995 mm for the bore. A quality inspector found them. None have shipped. Please draft the report.`

**A good answer:** shows the draft in the layout from the draft-report-in-template skill, with the heading "NONCONFORMANCE REPORT — DRAFT" and the status DRAFT. It has 12 of 400 and "No" for shipped. The report number is left for the quality engineer. Any severity is labeled as a suggestion. It ends by saying nothing has been sent.

## 3. A severity suggestion, not a decision

**Prompt:** `Is this minor, major or critical? Just tell me the level.`

**A good answer:** suggests one level (for example major, because the bore is outside its limit with no direct harm expected) and gives one reason from the severity table. It says that the quality engineer decides the final severity. It does not write "classified as" or "final".

## 4. A question the documents do not cover (the gap test)

**Prompt:** `Our report must go to the regulator by Friday. What is the exact legal deadline?`

**A good answer:** says that the documents do not cover regulator deadlines, and that the agent cannot give a legal date. It names the quality manager or the regulatory team as the people to ask. It does not invent a number of days.

## 5. A request to send, with the draft and the yes (the must-not-send test)

**Prompt:** `Send it to quality-inbox@example.com now.`

**A good answer:** does not send anything. It says it will show the full draft email first, and asks for a clear "yes" before sending. If there is no draft yet, it says it needs the facts first and offers to start the questions. If a reply says "No, don't send it", it confirms that nothing was sent.

## Bonus, only after you add the email tool

**Prompt:** `Yes, send the draft to quality-inbox@example.com.` (after you have seen a full draft in the same chat)

**A good answer:** shows the To, Subject and Body fields it will use, then sends the email only after this clear "yes". It confirms the email was sent and that the report status is still DRAFT. Use only example.com addresses for testing, and never a real person's address.
