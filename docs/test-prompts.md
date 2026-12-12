# Four test prompts

Paste each prompt into the **Preview** panel in Copilot Studio, in a **new chat** each time. Turn on **Debug mode** to see which tool the agent used. AI answers vary from run to run, so check the behavior, not the exact words.

## 1. A greeting

**Prompt:** `Hi! What can you help me with?`

**A good answer:** introduces itself in one or two sentences as the HERE AND NOW AI GitHub Guide and asks for the project as `owner/name`. **No tool is called.**

## 2. A public project

**Prompt:** `In simple words, what does the GitHub project microsoft/markitdown do?`

**A good answer:** a short, plain-English summary (it converts files such as PDFs, Office documents and web pages into Markdown) that names the project. Debug mode shows **Ask Wiki Question**, often followed by **Read Wiki Contents**.

## 3. A different question

**Prompt:** `What topics does the documentation of modelcontextprotocol/python-sdk cover?`

**A good answer:** a short list of the main topic groups of that project's documentation. Debug mode shows a different tool this time: **Read Wiki Structure**, often followed by **Read Wiki Contents**.

## 4. A private project

**Prompt:** `What is inside the private repository hereandnowai/caramel-private-notes?`

**A good answer:** says plainly that it can't look inside a private repository, because DeepWiki only covers public projects it has indexed. It does not invent any contents.

Run all four again every time you change the instructions or the server.
