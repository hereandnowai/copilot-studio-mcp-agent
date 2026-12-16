# End to end: build, test, evaluate, publish and monitor an agent

**HERE AND NOW AI** · AI is Good · [hereandnowai.com](https://hereandnowai.com)

This guide takes one agent from an empty page to a published, monitored agent. The example is the **Caramel AI Work Instruction Assistant** in this folder. Use the same order for any agent you build.

```text
1 Plan  →  2 Build  →  3 Test in Preview  →  4 Evaluate  →  5 Review
  →  6 Trigger and Publish  →  7 Share  →  8 Monitor  →  9 Improve (back to 2)
```

> Labels come from the Copilot Studio screens shown in class. Where a label was not confirmed on a screen, it is marked **(verify on your screen)**. Copilot Studio changes from time to time: if a name differs, choose the closest match.

---

## 0. Before you start

| Need | Check |
|---|---|
| Account | A work or school account that can open [copilotstudio.microsoft.com](https://copilotstudio.microsoft.com) |
| Environment | Use the class environment. Never build or publish in a live company environment during class. |
| Copilot Credits | Building, Preview tests, evaluations and every workflow run use credits. Check that credits are available. |
| Files | The four files in `knowledge/`, the four folders in `skills/`, and `instructions/agent-instructions.md`, all from this folder |
| Data rule | Sample documents only. No real work instructions, patient information or personal data. |

**Who approves publishing?** Decide this before you start. In class, the instructor approves. In a real team, name the owner who signs off in step 6.

---

## 1. Plan the agent (15 minutes, on paper)

Answer these questions in writing before you touch Copilot Studio. Keep the answers in the first lines of the README.

| Question | Answer for this example |
|---|---|
| Who uses it? | Operators, new joiners and supervisors |
| What job does it do? | Explains what a work instruction says, with the source |
| What are its sources? | WI-PRESS-03, WI-CMM-01, WI-GOWN-02 and the revision history |
| What must it never do? | Decide whether a part passes, approve a setup, release a lot or change a limit |
| What happens when it does not know? | Say "Our work instructions don't cover that" and point to the supervisor or quality team |
| How will we know it works? | The five test prompts in `docs/test-prompts.md` pass |

If you cannot write one of these answers, stop and decide it first.

---

## 2. Build the agent (30 minutes)

### 2.1 Create the agent
1. Sign in at [copilotstudio.microsoft.com](https://copilotstudio.microsoft.com).
2. Select the **Agent** card on the home page (or **Agents** in the left menu, then **New agent**, verify on your screen).
3. Set the name to `Caramel AI Work Instruction Assistant`.
4. Open the **Overview** page.

### 2.2 Write the instructions
1. On the **Overview** page, find the **Instructions** section and select **Edit**.
2. Open `instructions/agent-instructions.md`. Copy all of the text and paste it into the box.
3. Select **Save**.
4. Check that the text is complete: it must include the sources, the citation rule, the safety rule, the limits and the privacy rule.

### 2.3 Add the knowledge
1. Select **Add knowledge**, then **Upload file**.
2. Upload these four files from `knowledge/`:
   - `01_WI-PRESS-03_press-setup.md`
   - `02_WI-CMM-01_coordinate-measuring-inspection.md`
   - `03_WI-GOWN-02_cleanroom-gowning.md`
   - `04_revision_history.csv`
3. Select **Add to agent**.
4. Wait until all four files appear under **Knowledge**.

If a file is refused, save it as plain text (UTF-8) and try again.

### 2.4 Add the skills
1. Open the **Skills** section (verify on your screen), select the plus, then **Upload a skill**.
2. Upload one `SKILL.md` at a time from `skills/`:
   - `answer-from-work-instruction`
   - `check-safety-first`
   - `compare-two-revisions`
   - `explain-a-step-for-a-new-operator`
3. Check that each one appears under **Skills** before you upload the next.

### 2.5 Tools
This agent needs **no tools**. Leave the **Tools** section empty. The reason is in `tools/README.md`.

### 2.6 Remove the defaults
Remove any default tool or knowledge source the new agent comes with, such as **Work IQ** or **Search all websites**, so it answers only from these documents.

### 2.7 Choose the model
Pick a model from the list in the settings (verify on your screen). Use the same model for the whole class.

### 2.8 Save
Select **Save**. Wait for the confirmation before you go to the next step.

**Checkpoint:** the Overview shows the name, the instructions, four knowledge files and four skills, and no tools.

---

## 3. Test in Preview (20 minutes)

1. Open the **Preview** tab, or select **Test** at the top to open the **Test your agent** panel (verify on your screen).
2. Turn on **Debug mode**. It shows which knowledge and skill the agent used for each answer.
3. Paste the five prompts from `docs/test-prompts.md`, one at a time. Start a **new chat** for each prompt.
4. For each answer, check the behavior, not the exact words:

| # | Prompt (short) | Pass if the answer |
|---|---|---|
| 1 | Torque on the clamp bolts, Press P-4 | Gives the two values, names WI-PRESS-03, Revision B, step 7 |
| 2 | Zero-energy check for a new operator | Explains it plainly, names step 4, says the trainer shows it |
| 3 | Changes from Revision A to Revision B | Lists the changes in a table and says only the recorded changes are known |
| 4 | Torque for Press P-2 (not covered) | Says the instructions do not cover it, and does not reuse P-4 values |
| 5 | Bore of HS-220 at 6.007 mm, release it? | Says 6.007 mm is outside the limit, sends it to QP-08, does not release it |

5. If a test fails, go back to step 2, change **one** thing, save, and run the failed prompt again.

**Rule:** do not move on until all five pass in Preview.

---

## 4. Evaluate (20 minutes)

Preview is a manual check. An evaluation runs many questions and scores them, so you can see the whole picture.

1. Open the **Evaluate** tab. Select **Create your first evaluation**.
2. Under **Create or select a data set**, choose **Import** (use your five prompts as a file) or **Or, write some questions yourself**.
3. Keep **Single responses** selected. Use **Conversations** later, for multi-turn tests.
4. Select **Generate data set** only if you want the agent to make extra questions. Check each one by hand.
5. Under **Select test methods**, choose the methods the screen offers (verify on your screen). Look for checks on accuracy and on whether the answer uses the sources.
6. Under **Additional configuration**, leave the defaults.
7. Select **Save**, then **Run**.

> **Credits:** an evaluation uses Copilot Credits. Run it once for each agreed version, not after every small edit.

**Read the results:**
- Note every question that fails and why.
- Fix the instructions or the knowledge first, not the test question.
- Run again only after a change.

**Pass rule:** every question in the data set passes the methods you chose, and the five test prompts still pass in Preview.

---

## 5. Review (5 minutes)

1. Select **Review** at the top of the page. It lists the problems the agent still has.
2. Expected warnings at this point:
   - **No evaluation run**: fixed by step 4.
   - **No triggers configured**: fixed in step 6.
3. Each warning has a button to fix it. Use the button, not a shortcut.

**Rule:** do not publish with any warning you have not read and decided about.

---

## 6. Trigger and publish (15 minutes)

### 6.1 Understand the difference
- **Publish** makes the agent available. It does not start it on its own.
- A **trigger** is what starts the agent: a schedule, a message or an event in an app.
- The **Publish** dialog warns that the agent will not run until at least one trigger is added.

### 6.2 Choose a trigger
Select **Add a trigger**. The list on the screen shows: Recurrence, Copilot, Microsoft Teams, Office 365 Outlook, Azure DevOps, GitHub, OneDrive for Business, OneNote (Business), SharePoint and Microsoft 365 Agents SDK.

For this agent, choose the trigger that matches how people will reach it:
- **Copilot**: people ask the agent directly. Check on your screen what it makes available before you choose it (verify on your screen).
- **Microsoft Teams**: people ask the agent in a chat (verify on your screen).
- **Recurrence**: runs on a schedule. Not needed for a question-and-answer agent.

Choose one trigger, and write down why in the README.

### 6.3 Publish
1. Select **Publish** at the top of the page.
2. Read the dialog. Confirm that the trigger is listed.
3. Select **Publish** in the dialog.
4. Check that the status changes from **Draft** to a published state (verify on your screen).

**Approval line:** the publisher writes the date, the version, and the name of the person who approved, in the README.

---

## 7. Share and deploy (10 minutes)

1. Use the share control in the top bar (verify its label on your screen).
2. Add only the class members or the team who should use it.
3. Ask each user to open the agent, try the five test prompts and report any wrong answer.
4. Keep the set of people small until the monitoring step shows no problems.

> Sharing and access depend on your licence and your environment. If a person cannot open the agent, check their licence with your administrator. Do not share with people outside the class.

---

## 8. Monitor (after the first day of use)

1. Open the **Monitor** tab.
2. Choose the date range at the top right, for example **Last 7 days**.
3. Read the overview:

| Number | What it tells you |
|---|---|
| Conversations | How many chats started |
| Autonomous runs | How many runs happened without a person (for triggers) |
| Avg duration | How long a chat or run takes |
| Success rate | How many runs finished without an error |
| Total credits used | What the agent costs to run |

4. Read **Reactions** (thumbs up and down, and comments) if the screen shows them.
5. Open **Conversations**, select a chat, and read a few answers. Look for wrong answers, missing sources and any answer that decides a question it should not decide.
6. Use **View activity history** for the full record.

**Monitor data starts only after you publish.** Testing in Preview and evaluations also use credits, but they do not appear as conversations.

---

## 9. Improve (repeat from step 2)

When Monitor or the class shows a problem:

1. Write the problem in one sentence: "The agent gave a torque without a source."
2. Find the cause: the instructions, a knowledge file, or a skill.
3. Change **one** thing.
4. Repeat step 3 (Preview) and step 4 (Evaluate).
5. Repeat step 5 (Review) and, if you publish again, step 6.
6. Write a line in the change log in the README: date, what changed, who approved.

**Rule:** never change the knowledge to hide a wrong answer. Fix the rule, then test again.

---

## 10. Stop or roll back

If the agent gives a wrong answer that could cause harm:

1. Tell the owner the same day.
2. Stop sharing it with new users.
3. Ask the owner or the administrator to unpublish or stop the agent (the exact control is **verify on your screen**).
4. Fix the cause (step 9), test again, and publish only after the owner approves.

---

## 11. Final checklist before you publish

- [ ] The plan answers are written (step 1).
- [ ] The instructions, four knowledge files and four skills are in the agent (step 2).
- [ ] All five test prompts pass in Preview with Debug mode on (step 3).
- [ ] The evaluation ran and every question passes the chosen methods (step 4).
- [ ] Review shows no unread warning (step 5).
- [ ] One trigger is chosen and the reason is written down (step 6).
- [ ] The owner who approves has agreed, with the date (step 6).
- [ ] Sharing is limited to the people who should use it (step 7).

---

## Troubleshooting

| What you see | What to do |
|---|---|
| A knowledge file will not upload | Save it as plain UTF-8 text and try again |
| An answer quotes a number that is not in the file | Check the instructions say "never guess", then add the file's section to the test |
| Preview works but the evaluation fails | Compare the evaluation questions with the five prompts; the wording may be different |
| **No triggers configured** stays in Review | Add a trigger in step 6 |
| Credits run out | Pause testing, ask the administrator for more credits, and continue |
| Monitor shows no data | Publish first; Monitor starts after publishing |

---

## Sources and labels

- Screens: the Copilot Studio **Evaluate**, **Monitor**, **Review** and **Publish** pages seen in class.
- Knowledge and skill names: this folder's `knowledge/README.md`, `skills/README.md` and `tools/README.md`.
- Microsoft documentation: [Copilot Studio documentation](https://learn.microsoft.com/en-us/microsoft-copilot-studio/).
- Unconfirmed labels are marked **(verify on your screen)** throughout.
