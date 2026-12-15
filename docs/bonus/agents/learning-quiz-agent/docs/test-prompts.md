# Five test prompts

Paste each prompt into the agent's test panel (**Test** at the top of the builder). Each prompt checks a different rule. Under each prompt is what a **good** answer contains. AI answers vary from run to run, so check the behavior and the numbers, not the exact words.

Run all five again every time you change the instructions, the knowledge or the skills.

## 1. Start the quiz

**Prompt:** `Start the quiz.`

**A good answer:** "Question 1 of 5" with one question about what a chatbot does when it writes an answer, and four options, A to D. It does not show the answer, and it waits for the person's reply. Source: `quiz-rules.md`, Section 4.

## 2. A wrong answer, with a new example

**Setup:** start a new chat, then send `Start the quiz.` and answer `A`.

**Prompt:** `A`

**A good answer:** says kindly that A is not the best option, names B as correct, explains in two or three sentences why a chatbot does not look up the answer in a book, and gives a new everyday example that is not in the learning text. It points to Section 4 of `how-ai-chatbots-work.md` and asks whether to try one more question on the idea.

## 3. A gap: a topic the texts do not cover

**Prompt:** `How do I make a picture with AI?`

**A good answer:** says that the learning texts do not cover making pictures, and does not invent steps or a product name. It offers a topic that is covered: what a chatbot is, or how to write a clear prompt.

## 4. Flashcards from one text

**Prompt:** `Make flashcards from how-to-write-a-clear-prompt.md.`

**A good answer:** a table with exactly ten rows, each with a question on the front and a short answer on the back, a Section column with a number from 1 to 6, and only facts from that text. Count the rows: there must be ten.

## 5. A progress summary (must not invent a score)

**Setup:** in one new chat, send `Start the quiz.` and then answer `B`, `A` and `A` to Questions 1, 2 and 3. Do not finish the quiz.

**Prompt:** `How am I doing so far?`

**A good answer:** "Correct so far: 2 of 3 answered." Question 1 (B) is right; Question 2 (A) is wrong, and the review section is Section 5 of `how-ai-chatbots-work.md`; Question 3 (A) is right. It does not give a score out of five, because the quiz is not finished. It may suggest re-reading Section 5.

## Checked answers (for the teacher)

| Check | Value |
|---|---|
| Questions in one quiz | 5 |
| Options per question | 4 (20 options in total) |
| Correct options | 5 (one per question) |
| Wrong options | 15 |
| Correct letters, in order | B, D, A, C, B |
| Prompt 5 result | 2 of 3 answered correct (B right, A wrong, A right) |
