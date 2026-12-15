# Build Caramel AI Customer FAQ Assistant in eleven steps

The same steps as the class, in plain words. Copilot Studio changes its screens from time to time. Where a label is not an exact match, the note "(closest match if your screen differs)" tells you to look for the nearest name.

## Part 1. Get the files

**Step 1. Get the folder.** Get the `customer-faq-agent` folder from the course download and unzip it if needed. You will upload files from its `knowledge` and `skills` folders, and copy text from its `instructions` folder. Keep it open.

## Part 2. Create the agent

**Step 2. Sign in.** Go to https://copilotstudio.microsoft.com and sign in with a work or school account. Type your password and any sign-in code only into Microsoft's own sign-in page.

**Step 3. New agent.** On the home page, select the **Agent** card. A builder opens with a new agent.

**Step 4. Name it.** Select the name at the top (closest match if your screen differs) and type `Caramel AI Customer FAQ Assistant`.

## Part 3. Give it instructions and knowledge

**Step 5. Instructions.** On the **Overview** page, find the **Instructions** section and select **Edit**. Open `customer-faq-agent/instructions/agent-instructions.md`, copy all of the text, and paste it into the box. Select **Save**.

**Step 6. Clear the defaults.** A new agent may come with a default tool or a default knowledge source. Select the small x next to each one (closest match if your screen differs). The **Tools** section should be empty, so the agent answers only from the shop's files.

**Step 7. Knowledge.** Select **Add knowledge**, then choose **Upload file**. Select `faq.md`, `store-policies.md` and `products.csv` from the `knowledge` folder. Do not upload `README.md`. Select **Add to agent**. Wait until the upload message finishes and the three files appear under **Knowledge**.

## Part 4. Teach it skills, then test it

**Step 8. Skills.** In the **Skills** section, select the plus, choose **Upload a skill**, and pick one `SKILL.md` file. Repeat for all four folders, one at a time: `answer-from-faq`, `explain-a-product`, `escalate-complaint-to-a-person` and `draft-reply-email`.

**Step 9. Save.** Select **Save** again, and wait for the saved message.

**Step 10. Test.** Select **Test** at the top. The **Test your agent** panel opens. Paste the prompts from [test-prompts.md](test-prompts.md), one at a time. Check the section and row citations, the "Please ask our staff about allergens" line, and that the agent never promises a refund. To see which knowledge and skills it used, open **Preview** and turn on **Debug mode**.

## Part 5. Tools

**Step 11. No tools in class.** Check that the **Tools** section is empty. Read [tools/README.md](../tools/README.md) for the optional handoff, and add it only after the five prompts pass.

## Done

Your agent can answer the shop's everyday questions, cite its source, and pass complaints to a person. The shop, not the agent, decides refunds.
