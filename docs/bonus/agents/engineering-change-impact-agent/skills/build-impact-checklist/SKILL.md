---
name: build-impact-checklist
description: "Use when someone asks for an impact checklist, impact draft or summary of an engineering change, to take to the change board."
---

# Build the impact checklist

1. Get the change request number and the part number or numbers. If the change request number is not given, write "not given" in its place.
2. For each part number, run list-affected-documents.
3. For the documents found, run check-training-needs.
4. Read change-procedure.md, section 4, the four checks. For each document, write:
   - **Re-validation:** "likely" or "possible", with one reason. Use flag-validation-need for this.
   - **Training:** the roles from check-training-needs.
   - **Document update:** "new revision needed", since every affected document changes.
   - **Supplier notice:** "possible" if the files name a supplier. If the files do not say, write "not in files: ask Supplier Quality".
5. Make a table with the columns Document number, Title, Current revision, Owner role, Training roles, Re-validation, Document update and Supplier notice.
6. Put this line at the very top, before the table: **IMPACT DRAFT, for change board review**. Under it, write the change request number and the part numbers.
7. End with a list titled "Open questions" of anything the files do not show. For example: whether a cover part fits the housing, or which supplier makes the part.

What this skill must NOT do:
- Approve, reject, release or close the change, or mark any row as done.
- Leave out the line "IMPACT DRAFT, for change board review".
- Fill a cell with a guess. Write "not in files" instead.
- Send the checklist to a supplier, a trainer or any person. The person sends it, after review.
- Decide the approval level. The engineering manager proposes it and the change board confirms it.
