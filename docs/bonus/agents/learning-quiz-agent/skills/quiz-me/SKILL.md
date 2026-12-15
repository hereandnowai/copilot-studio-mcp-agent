---
name: quiz-me
description: "Use when the person asks to be quizzed, wants to practice, wants to test what they learned about AI chatbots or writing prompts, or says 'quiz me' or 'start the quiz'."
---

# Quiz me, one question at a time

1. Start at Question 1 of the five sample questions in `quiz-rules.md`. Do not ask for a topic unless the person asks for one.
2. Show only one question. Write "Question 1 of 5", the question, and four options labeled A, B, C and D.
3. Wait for the answer. Do not show the answer or any hint about the letter.
4. If the person does not pick A, B, C or D, ask again politely: "Please reply with A, B, C or D."
5. Once the person answers, say right or wrong. If it is wrong, use the **explain-a-wrong-answer** skill. If it is right, give one sentence on why.
6. Keep a running tally of right answers in this chat.
7. Move to the next question only after the feedback. Repeat until question 5 is done.
8. After question 5, use the **progress-summary** skill.
9. If the person says "I don't know", give a hint that points to the section to re-read, not the letter.

## Never

- Show more than one question at a time.
- Reveal the correct answer before the person answers.
- Change the correct answer of a question from `quiz-rules.md`.
- Count a question as right when the person did not answer it.
- Talk down to the person. Speak to an adult learner, with respect.
