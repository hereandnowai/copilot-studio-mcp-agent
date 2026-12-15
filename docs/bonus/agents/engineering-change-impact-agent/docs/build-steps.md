# Build Caramel AI Engineering Change Impact Agent in about 30 to 45 minutes

The steps use the labels Copilot Studio shows. Labels can change over time. Where a label is not verified, the step says "(closest match if your screen differs)".

## Part 1. Get the files

**Step 1. Copy the folder.** Find the `engineering-change-impact-agent` folder on your computer and copy it to a place you can find, such as Downloads. You will upload files from its `knowledge` and `skills` folders, and copy text from its `instructions` folder.

## Part 2. Create the agent

**Step 2. Sign in.** Go to https://copilotstudio.microsoft.com and sign in with a work or school account. Type your password only on Microsoft's own sign-in page.

**Step 3. Create the agent.** On the home page, select the **Agent** card.

**Step 4. Name it.** Give the agent the name `Caramel AI Engineering Change Impact Agent`. Select the name at the top of the builder and type it (closest match if your screen differs).

## Part 3. Give it instructions and knowledge

**Step 5. Instructions.** Open the **Overview** page. In the **Instructions** section, select **Edit**. Open `instructions/agent-instructions.md`, copy all of its text, paste it into the box, then select **Save**.

**Step 6. Add knowledge.** Select **Add knowledge**, then **Upload file**. Choose the three files from the `knowledge` folder: `document-register.csv`, `training-matrix.csv` and `change-procedure.md`. Select **Add to agent**. Wait until the upload message finishes and all three files appear.

**Step 7. Remove defaults.** If the agent came with a default knowledge source or a default tool, remove it, so the agent answers from your three files only (closest match if your screen differs).

## Part 4. Teach the four skills

**Step 8. Upload skills.** Find the **Skills** section. Select **Upload a skill** and choose one `SKILL.md` file. Do this four times, one file at a time:

1. `skills/list-affected-documents/SKILL.md`
2. `skills/check-training-needs/SKILL.md`
3. `skills/build-impact-checklist/SKILL.md`
4. `skills/flag-validation-need/SKILL.md`

Wait for the short confirmation after each one.

## Part 5. Tools and save

**Step 9. Tools.** This class version needs no tool. Leave the **Tools** section empty. Read [tools/README.md](../tools/README.md) for the three questions to ask IT before any real version connects to a live system.

**Step 10. Save.** Save the agent again. Wait for the confirmation.

## Part 6. Test it

**Step 11. Test.** Select **Test** at the top of the screen. The **Test your agent** panel opens. Paste the prompts from [test-prompts.md](test-prompts.md), one at a time, and compare each answer with the checked answers there.

**Step 12. Check the trail.** Open **Preview**, then turn on **Debug mode**. Check that the answer names the knowledge file and the skill it used. If it did not, go back to Step 6 or Step 8.

## Done

The agent drafts the lists and marks them "IMPACT DRAFT, for change board review". It does not approve, sign off or notify anyone. Run all five prompts again after any change to the instructions, the knowledge or the skills.
