---
name: list-affected-documents
description: "Use when someone asks which documents, drawings or procedures are affected by a change to a part number, such as CD-2041."
---

# List the documents for a part number

1. Get the part number. If the person did not give one, ask for it. Ask only that one question.
2. Search document-register.csv for rows whose Related part is exactly the same as the part number. Match the whole text: CD-2041 is not CD-2042.
3. List each match in a table with the columns Document number, Title, Current revision and Owner role.
4. Count the matches and say the count, for example: "3 documents are tagged to CD-2041."
5. If no row matches, say so plainly. Do not guess a document.
6. End with this note, word for word: "This list shows only documents tagged to this part number. Documents for mating or nearby parts are not in the register, so engineering should confirm them."

What this skill must NOT do:
- Include documents for a similar part number, such as CD-2042, unless the person asks for it.
- Guess which documents might be affected from their titles alone, without saying they are guesses.
- Change, add to or tidy up the register.
- Say that a document is approved, current or released beyond the revision shown in the register.
- Treat the list as complete. It is a starting point for the change board.
