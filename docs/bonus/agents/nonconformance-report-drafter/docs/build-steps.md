# Build Caramel AI Nonconformance Report Drafter in nine steps

The same steps in plain words. Copilot Studio changes its screens from time to time. If a label on your screen is slightly different, look for the closest match.

## Part 1. Get the files

**Step 1. Open the folder.** Find the folder `nonconformance-report-drafter` on your computer. Keep it open: you will copy text from `instructions/` and upload files from `knowledge/` and `skills/`.

## Part 2. Create the agent

**Step 2. Sign in.** Go to https://copilotstudio.microsoft.com and sign in with a work or school account. Type your password only into Microsoft's own sign-in page.

**Step 3. New agent.** On the home page, select the **Agent** card. Give the agent the name `Caramel AI Nonconformance Report Drafter`. (Closest match if your screen differs: select the default name at the top of the Overview page and type the new name.)

## Part 3. Give it instructions and knowledge

**Step 4. Instructions.** On the **Overview** page, find the **Instructions** section and select **Edit**. Open `instructions/agent-instructions.md`, copy all of the text, and paste it into the box. Select **Save**.

**Step 5. Clear the defaults.** A new agent can come with a default knowledge source or tool. Remove them, so the agent answers only from the quality documents. (Closest match if your screen differs: select the small remove control next to each default item.)

**Step 6. Knowledge.** In the **Knowledge** section, select **Add knowledge**, then **Upload file**. Go to `nonconformance-report-drafter/knowledge/` and select all four files: `01_QP-08_nonconformance-procedure.md`, `02_severity-classification.md`, `03_disposition-options.md` and `04_example-report_INVENTED.md`. Select **Add to agent**. Wait until the upload message finishes and the four files appear under Knowledge.

## Part 4. Teach it skills, then test it

**Step 7. Skills.** In the **Skills** section, select **Upload a skill**. Go to `nonconformance-report-drafter/skills/collect-facts-one-at-a-time/` and pick `SKILL.md`. Repeat for the other three folders, one `SKILL.md` at a time: `draft-report-in-template`, `suggest-severity-only` and `summarize-containment`.

**Step 8. Save.** Select **Save** on the Overview page. Check that the instructions, the four knowledge files and the four skills are still there.

**Step 9. Test.** Select **Test** at the top of the page. The **Test your agent** panel opens. Paste the five prompts from [test-prompts.md](test-prompts.md), one at a time. Check that the agent asks one question at a time, that every draft says DRAFT, that severity is only a suggestion, and that it sends nothing without a clear "yes". If an answer looks wrong, turn on **Debug mode** in Preview to see more about how the agent answered (closest match if your screen differs).

## Part 5. Connect one tool (optional)

**Step 10. Add the email tool.** Only after the tests pass, go to the **Tools** section, select **Add a tool**, search for **Office 365 Outlook**, choose **Send an email (V2)**, and select **Add**. Select **Save**. Test it with a draft only, and reply "No, don't send it." Never email real people. Details: [tools/README.md](../tools/README.md).

## Done

A trial lets you build and test the agent, but not publish it. The agent can still make mistakes, so a quality engineer checks every field before a report is used.
