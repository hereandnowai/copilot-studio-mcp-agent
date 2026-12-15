# Build Caramel AI Work Instruction Assistant in nine steps

The same steps in plain words. Copilot Studio changes its screens from time to time. If a label on your screen is slightly different, look for the closest match.

## Part 1. Get the files

**Step 1. Open the folder.** Find the folder `work-instruction-assistant` on your computer. Keep it open: you will copy text from `instructions/` and upload files from `knowledge/` and `skills/`.

## Part 2. Create the agent

**Step 2. Sign in.** Go to https://copilotstudio.microsoft.com and sign in with a work or school account. Type your password only into Microsoft's own sign-in page.

**Step 3. New agent.** On the home page, select the **Agent** card. Give the agent the name `Caramel AI Work Instruction Assistant`. (Closest match if your screen differs: select the default name at the top of the Overview page and type the new name.)

## Part 3. Give it instructions and knowledge

**Step 4. Instructions.** On the **Overview** page, find the **Instructions** section and select **Edit**. Open `instructions/agent-instructions.md`, copy all of the text, and paste it into the box. Select **Save**.

**Step 5. Clear the defaults.** A new agent can come with a default knowledge source or tool. Remove them, so the agent answers only from the work instructions. (Closest match if your screen differs: select the small remove control next to each default item.) Add no tool in this build.

**Step 6. Knowledge.** In the **Knowledge** section, select **Add knowledge**, then **Upload file**. Go to `work-instruction-assistant/knowledge/` and select all four files: `01_WI-PRESS-03_press-setup.md`, `02_WI-CMM-01_coordinate-measuring-inspection.md`, `03_WI-GOWN-02_cleanroom-gowning.md` and `04_revision_history.csv`. Select **Add to agent**. Wait until the upload message finishes and the four files appear under Knowledge.

## Part 4. Teach it skills, then test it

**Step 7. Skills.** In the **Skills** section, select **Upload a skill**. Go to `work-instruction-assistant/skills/answer-from-work-instruction/` and pick `SKILL.md`. Repeat for the other three folders, one `SKILL.md` at a time: `explain-a-step-for-a-new-operator`, `check-safety-first` and `compare-two-revisions`.

**Step 8. Save.** Select **Save** on the Overview page. Check that the instructions, the four knowledge files and the four skills are still there.

**Step 9. Test.** Select **Test** at the top of the page. The **Test your agent** panel opens. Paste the five prompts from [test-prompts.md](test-prompts.md), one at a time. Check that every answer names a document, a revision and a step, that it refuses to approve or release anything, and that it says so when the documents do not cover a question. If an answer looks wrong, turn on **Debug mode** in Preview to see more about how the agent answered (closest match if your screen differs).

## Done

Tools: none in this build. The agent can still make mistakes, so check every number against the controlled copy in your plant's document system before anyone uses it at a station. See [tools/README.md](../tools/README.md) for why, and for what a later tool could be.
