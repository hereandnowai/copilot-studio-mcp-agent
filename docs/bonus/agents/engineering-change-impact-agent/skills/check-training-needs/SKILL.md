---
name: check-training-needs
description: "Use when someone asks who must be trained on a document, or which roles are needed for a set of documents in a change."
---

# Check the training needs

1. Take the document numbers from the person, or from list-affected-documents.
2. For each document number, find its row in training-matrix.csv. Read the roles in the second column. The roles are separated by semicolons.
3. Make a table with the columns Document number, Roles that must be trained and Sign-off needed.
4. Combine the roles across all the documents. List each role once, with the documents that need it. Give the count: for example, "5 different roles in total."
5. Say the limit plainly: "The training matrix says who must be trained. It does not show who has been trained, because training records are not in these files."

What this skill must NOT do:
- Say that a person or a role has finished training, or has not.
- Name a person. Name roles only.
- Invent a role that is not in the matrix.
- Sign off, mark as done or close any training.
- Say how long training takes unless the files say so. They do not.
