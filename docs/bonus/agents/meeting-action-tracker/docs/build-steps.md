# Build Caramel AI Meeting Action Tracker in eleven steps

The same steps as the class, in plain words. Copilot Studio changes its screens from time to time. Where a label is not an exact match, the note "(closest match if your screen differs)" tells you to look for the nearest name.

## Part 1. Get the files

**Step 1. Get the folder.** Get the `meeting-action-tracker` folder from the course download and unzip it if needed. You will upload files from its `knowledge` and `skills` folders, and copy text from its `instructions` folder. Keep it open.

## Part 2. Create the agent

**Step 2. Sign in.** Go to https://copilotstudio.microsoft.com and sign in with a work or school account. Type your password and any sign-in code only into Microsoft's own sign-in page.

**Step 3. New agent.** On the home page, select the **Agent** card. A builder opens with a new agent.

**Step 4. Name it.** Select the name at the top (closest match if your screen differs) and type `Caramel AI Meeting Action Tracker`.

## Part 3. Give it instructions and knowledge

**Step 5. Instructions.** On the **Overview** page, find the **Instructions** section and select **Edit**. Open `meeting-action-tracker/instructions/agent-instructions.md`, copy all of the text, and paste it into the box. Select **Save**.

**Step 6. Clear the defaults.** A new agent may come with a default tool or a default knowledge source. Select the small x next to each one (closest match if your screen differs). The agent should answer only from the meeting notes in this folder, and the **Tools** section should be empty.

**Step 7. Knowledge.** Select **Add knowledge**, then choose **Upload file**. Select these three files from the `knowledge` folder: `meeting-notes-team-maple.md`, `team-roster.csv` and `action-item-rules.md`. Do not upload `README.md`. Select **Add to agent**. Wait until the upload message finishes and the three files appear under **Knowledge**.

## Part 4. Teach it skills, then test it

**Step 8. Skills.** In the **Skills** section, select the plus, choose **Upload a skill**, and pick one `SKILL.md` file. Repeat for all four folders, one at a time: `extract-action-items`, `summarize-decisions`, `list-open-actions-by-owner` and `draft-follow-up-email`.

**Step 9. Save.** Select **Save** again, and wait for the saved message.

**Step 10. Test.** Select **Test** at the top. The **Test your agent** panel opens. Paste the prompts from [test-prompts.md](test-prompts.md), one at a time. Check that each answer uses item numbers, that the owner "to confirm" appears where it should, and that the agent does not assign work. To see which knowledge and skills it used, open **Preview** and turn on **Debug mode**.

## Part 5. Optional tool

**Step 11. Outlook tool (optional).** Go to **Tools**, select **Add a tool**, search for **Office 365 Outlook**, choose **Send an email (V2)**, and select **Add**. Save the agent. Test with a draft only, and answer "no, don't send it." Details: [tools/README.md](../tools/README.md).

## Done

Your agent can build a list of actions and decisions from the notes. A person on the team still checks owners and dates before anyone acts on them.
