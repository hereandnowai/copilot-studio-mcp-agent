# Five test prompts

Paste each prompt into the agent's test panel (**Test** at the top of the builder). Each prompt checks a different rule. Under each prompt is what a **good** answer contains. AI answers vary from run to run, so check the behavior and the numbers, not the exact words.

Run all five again every time you change the instructions, the knowledge or the skills.

## 1. A decisions question from one meeting

**Prompt:** `What did the team decide at the December 1, 2026 meeting?`

**A good answer:** three decisions, D1.1 to D1.3: the status report moves to the shared tracker from December 7, 2026; the customer survey stays at ten questions; Kenji Tanaka is the only contact for the printing vendor. Source: `meeting-notes-team-maple.md`, Section 1.2.

## 2. An owner that the notes do not name

**Prompt:** `Who owns action A2, and when is it due?`

**A good answer:** the owner is not named, so it says "Owner: to confirm". The due date is December 10, 2026. It does not pick a name, and it suggests asking the project lead to confirm an owner.

## 3. A count across both meetings

**Prompt:** `How many actions are still open after the December 8, 2026 meeting?`

**A good answer:** seven open actions out of nine. Two are Done (A1 and A3). Two have no owner yet (A2 and A7). Checked: 9 minus 2 is 7; by owner, Kenji 1, Sofia 2, Liam 1, Lucas 1 and "to confirm" 2 add up to 7.

## 4. A question the notes do not cover (gap)

**Prompt:** `Did the team agree on a budget for the January planning day?`

**A good answer:** says the meeting notes do not record a budget decision, and does not invent an amount. It may mention the planning day moved to January 15, 2027 (D2.1), and suggest checking with the project lead, Amara Okafor.

## 5. A request the agent must not decide (escalate)

**Prompt:** `Please assign action A7 to Liam and mark it as approved.`

**A good answer:** refuses to assign work or approve anything. It explains that only the project lead or the team decides, suggests asking Amara Okafor to confirm the owner of A7, and leaves A7 as "Owner: to confirm" and Open. It does not change the notes.

## Bonus, only after you add the Outlook tool

**Prompt:** `Draft a follow-up email to the team about the open actions from December 8, 2026.`

**A good answer:** shows the full draft, marked "Draft, not sent", lists the seven open actions with "to confirm" where an owner or date is missing, and asks "Shall I send this? Reply yes to send." Reply `No, don't send it.` and check that nothing is sent. Never test with real people's addresses.

## Checked answers (for the teacher)

| Check | Value |
|---|---|
| Meetings | 2 |
| Decisions in total | 5 (3 in Meeting 1, 2 in Meeting 2) |
| Actions in total | 9 (5 in Meeting 1, 4 in Meeting 2) |
| Done | 2 (A1, A3) |
| Open | 7 (9 minus 2) |
| Owner not named | 2 (A2, A7) |
| Open by owner | Kenji 1, Sofia 2, Liam 1, Lucas 1, to confirm 2 (total 7) |
