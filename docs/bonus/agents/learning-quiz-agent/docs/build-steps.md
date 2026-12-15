# Build Caramel AI Learning Quiz in eleven steps

The same steps as the class, in plain words. Copilot Studio changes its screens from time to time. Where a label is not an exact match, the note "(closest match if your screen differs)" tells you to look for the nearest name.

## Part 1. Get the files

**Step 1. Get the folder.** Get the `learning-quiz-agent` folder from the course download and unzip it if needed. You will upload files from its `knowledge` and `skills` folders, and copy text from its `instructions` folder. Keep it open.

## Part 2. Create the agent

**Step 2. Sign in.** Go to https://copilotstudio.microsoft.com and sign in with a work or school account. Type your password and any sign-in code only into Microsoft's own sign-in page.

**Step 3. New agent.** On the home page, select the **Agent** card. A builder opens with a new agent.

**Step 4. Name it.** Select the name at the top (closest match if your screen differs) and type `Caramel AI Learning Quiz`.

## Part 3. Give it instructions and knowledge

**Step 5. Instructions.** On the **Overview** page, find the **Instructions** section and select **Edit**. Open `learning-quiz-agent/instructions/agent-instructions.md`, copy all of the text, and paste it into the box. Select **Save**.

**Step 6. Clear the defaults.** A new agent may come with a default tool or a default knowledge source. Select the small x next to each one (closest match if your screen differs). The **Tools** section should be empty, and the agent should answer only from the three knowledge files.

**Step 7. Knowledge.** Select **Add knowledge**, then choose **Upload file**. Select `how-ai-chatbots-work.md`, `how-to-write-a-clear-prompt.md` and `quiz-rules.md` from the `knowledge` folder. Do not upload `README.md`. Select **Add to agent**. Wait until the upload message finishes and the three files appear under **Knowledge**.

## Part 4. Teach it skills, then test it

**Step 8. Skills.** In the **Skills** section, select the plus, choose **Upload a skill**, and pick one `SKILL.md` file. Repeat for all four folders, one at a time: `quiz-me`, `explain-a-wrong-answer`, `make-flashcards-from-a-text` and `progress-summary`.

**Step 9. Save.** Select **Save** again, and wait for the saved message.

**Step 10. Test.** Select **Test** at the top. The **Test your agent** panel opens. Paste the prompts from [test-prompts.md](test-prompts.md), one at a time, each in a new chat unless the prompt says otherwise. Check that the agent asks one question at a time and does not reveal answers early. To see which knowledge and skills it used, open **Preview** and turn on **Debug mode**.

## Part 5. Tools

**Step 11. No tools.** Check that the **Tools** section is empty. The quiz does not need one. Read [tools/README.md](../tools/README.md) to see why, and what to do if you want to add one later.

## Done

Your agent can quiz an adult learner on how chatbots work and how to write a clear prompt, and explain every wrong answer.
