# Build Caramel AI Research Papers Assistant in about 30 minutes

The steps in plain words. Copilot Studio changes its screens from time to time: if a label on your screen is slightly different, look for the closest match.

## Part 1. Get the files

**Step 1. Get the folder.** Your course gives you the ZIP or the repository link. Unzip it so you have a folder called `ai-research-papers-assistant` with these folders inside: `instructions`, `knowledge`, `skills`, `tools` and `docs`. Keep this folder open: you will come back to it several times.

## Part 2. Create the agent

**Step 2. Sign in.** Go to https://copilotstudio.microsoft.com and sign in with a work or school account. Your password and any sign-in code go only into Microsoft's own sign-in page, never into a chat.

**Step 3. New agent.** On the home page, select the **Agent** card. A builder opens.

**Step 4. Name it.** Select the name at the top, and type `Caramel AI Research Papers Assistant`.

## Part 3. Give it a job description and a reading pile

**Step 5. Instructions.** Open `ai-research-papers-assistant/instructions/agent-instructions.md`, copy all of the text, and go to the **Overview** page. In the **Instructions** section, select **Edit**, paste the text into the box, and select **Save**.

**Step 6. Clear the defaults.** A new agent can come with default tools and default knowledge sources. Remove them, so the agent answers only from our files. The **Tools** section should be empty before you add anything else. (Closest match if your screen differs.)

**Step 7. Knowledge.** Select **Add knowledge**, choose **Upload file**, go to `ai-research-papers-assistant/knowledge/`, and select the three files: `paper-digest-december-2026.md`, `glossary-for-beginners.md` and `how-to-read-an-ai-paper.md`. Select **Add to agent**. Wait until the upload message finishes, and the three files appear under Knowledge.

## Part 4. Teach it four routines, then test it

**Step 8. Skills.** In the **Skills** section, select **Upload a skill**. Go to `ai-research-papers-assistant/skills/summarize-one-paper/` and pick `SKILL.md`. A short "Skill added" message appears. Repeat for the other three folders, one `SKILL.md` at a time: `compare-two-papers`, `explain-a-term-with-example` and `find-papers-on-a-topic`.

**Step 9. Save.** Save the agent again, so the instructions, knowledge and skills are all kept.

**Step 10. Test.** Select **Test** at the top of the screen. The **Test your agent** panel opens. Paste the five prompts from [test-prompts.md](test-prompts.md), one at a time. Check that each answer names its source, that it says "not in the digest" when the paper or topic is missing, and that it never claims more than a summary says.

**Step 11. Check the sources.** In the test panel, turn on **Debug mode** (found in Preview; closest match if your screen differs). Use it to see which knowledge file each answer came from. If an answer used no file, fix the instructions or re-upload the knowledge, then test again.

## Part 5. Add the optional search test

**Step 12. Tool (optional).** Read [tools/README.md](../tools/README.md) first. It explains why arXiv results may not parse well. If you want to try it, go to **Tools**, select **Add a tool**, create a custom connector from `tools/arxiv-search-openapi.yaml`, add it to the agent, and save. Then test with the two search prompts in the tools README. If the results are unreadable, delete the tool. The digest still works without it.

## Done

A trial lets you build and test the agent, but not publish it. The agent can still make mistakes, and summaries are not the papers, so read the original before you rely on any claim.
