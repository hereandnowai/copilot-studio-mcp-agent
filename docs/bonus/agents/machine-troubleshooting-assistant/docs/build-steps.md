# Build Caramel AI Machine Troubleshooting Assistant in eleven steps

The same steps as the class walkthrough, in plain words. Copilot Studio changes its screens from time to time. If a label on your screen is slightly different, look for the closest match. Labels marked "(closest match if your screen differs)" are not verified on every screen.

## Part 1. Get the files

**Step 1. Get the folder.** Open the classroom copy of `machine-troubleshooting-assistant`, or unzip the downloaded file. Keep this folder open. You will come back to it for the instructions, the knowledge, the skills and the tool.

## Part 2. Create the agent

**Step 2. Sign in.** Go to https://copilotstudio.microsoft.com and sign in with a work or school account. Type your password only into Microsoft's own sign-in page, never into a chat.

**Step 3. New agent.** On the home page, select the **Agent** card. A builder opens with a new agent called Untitled Agent.

**Step 4. Name it.** Select the name at the top, and type `Caramel AI Machine Troubleshooting Assistant`.

## Part 3. Give it a job description and clear the defaults

**Step 5. Instructions.** Open `instructions/agent-instructions.md` and copy all of the text. On the **Overview** page, find the **Instructions** section, select **Edit**, paste the text, and select **Save**.

**Step 6. Clear the defaults.** A new agent can come with a default tool and a default knowledge source. Select the small x on each one. If it asks "Remove tool?", select **Remove**. (Closest match if your screen differs.) The agent should now answer only from its own files, and the **Tools** section should be empty until Step 11.

## Part 4. Add the knowledge

**Step 7. Knowledge.** Select **Add knowledge**, then **Upload file**. Go to the `knowledge/` folder and select the three files: `press-3-manual-excerpt.md`, `breakdown-log.csv` and `spare-parts.csv`. Select **Add to agent**. Wait until the upload message finishes and the three files appear under Knowledge.

## Part 5. Teach it skills, then save

**Step 8. Skills.** Open **Skills**, select the plus, and choose **Upload a skill**. Pick one `SKILL.md` from each folder in `skills/`, one at a time: `diagnose-from-symptom`, `check-breakdown-history`, `check-spare-parts` and `escalate-to-maintenance-lead`. Wait for each "Skill added" message.

**Step 9. Save.** Select **Save** at the top of the agent. Wait for the confirmation that the agent is saved.

## Part 6. Test it

**Step 10. Test.** Select **Test** at the top. The **Test your agent** panel opens. Paste each of the five prompts from [test-prompts.md](test-prompts.md), one at a time. Compare each answer with the "good answer" notes. If something is wrong, check the instructions and the knowledge, then save and test again.

## Part 7. Optional email tool

**Step 11. Tools (optional).** Open **Tools**, select **Add a tool**, search for **Office 365 Outlook**, and choose **Send an email (V2)**. Select **Add**. Save the agent. Test with a draft only, and answer "No, don't send it." Details are in [tools/README.md](../tools/README.md).

## Done

Open **Activity** to see the agent's run history if you want to check what it did. **Publish** is the last step, and only when your organization allows it. A trial can build and test the agent, but may not publish it. A maintenance person checks anything that affects safety before anyone acts on an answer.
