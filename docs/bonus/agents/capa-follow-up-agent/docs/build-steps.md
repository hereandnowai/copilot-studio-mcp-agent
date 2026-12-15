# Build Caramel AI CAPA Follow-up Agent in eleven steps

The same steps as the class walkthrough, in plain words. Copilot Studio changes its screens from time to time. If a label on your screen is slightly different, look for the closest match. Labels marked "(closest match if your screen differs)" are not verified on every screen.

## Part 1. Get the files

**Step 1. Get the folder.** Open the classroom copy of `capa-follow-up-agent`, or unzip the downloaded file. Keep this folder open. You will come back to it for the instructions, the knowledge, the skills and the workflow.

## Part 2. Create the agent

**Step 2. Sign in.** Go to https://copilotstudio.microsoft.com and sign in with a work or school account. Type your password only into Microsoft's own sign-in page, never into a chat.

**Step 3. New agent.** On the home page, select the **Agent** card. A builder opens with a new agent called Untitled Agent.

**Step 4. Name it.** Select the name at the top, and type `Caramel AI CAPA Follow-up Agent`.

## Part 3. Give it a job description and clear the defaults

**Step 5. Instructions.** Open `instructions/agent-instructions.md` and copy all of the text. On the **Overview** page, find the **Instructions** section, select **Edit**, paste the text, and select **Save**. Check that the as-of date 2026-12-15 is in the text.

**Step 6. Clear the defaults.** A new agent can come with a default tool and a default knowledge source. Select the small x on each one. If it asks "Remove tool?", select **Remove**. (Closest match if your screen differs.) The **Tools** section should be empty until Step 11.

## Part 4. Add the knowledge

**Step 7. Knowledge.** Select **Add knowledge**, then **Upload file**. Go to the `knowledge/` folder and select the three files: `capa-list.csv`, `capa-procedure.md` and `reminder-template.md`. Select **Add to agent**. Wait until the upload message finishes and the three files appear under Knowledge.

## Part 5. Teach it skills, then save

**Step 8. Skills.** Open **Skills**, select the plus, and choose **Upload a skill**. Pick one `SKILL.md` from each folder in `skills/`, one at a time: `find-overdue-capas`, `summarize-by-owner`, `draft-reminder` and `explain-capa-stages`. Wait for each "Skill added" message.

**Step 9. Save.** Select **Save** at the top of the agent. Wait for the confirmation that the agent is saved.

## Part 6. Test it

**Step 10. Test.** Select **Test** at the top. The **Test your agent** panel opens. Paste each of the five prompts from [test-prompts.md](test-prompts.md), one at a time. Compare each answer with the "good answer" notes. If something is wrong, check the instructions and the knowledge, then save and test again.

## Part 7. Optional daily workflow

**Step 11. Workflow (optional).** Select **Workflows** in the left menu, then **New workflow**. Name it `CAPA Daily Reminder`. Build the steps in [tools/workflow-capa-daily-reminder.md](../tools/workflow-capa-daily-reminder.md). Before you run it, remember that each run uses Copilot Credits and test runs count too. Run it once with **Test**, check **Activity**, and turn it off after class.

## Done

Use **Activity** to see the run history of the workflow. **Publish** is the last step, and only when your organization allows it. A trial can build and test the agent, but may not publish it. A quality person checks any answer before it leads to action.
