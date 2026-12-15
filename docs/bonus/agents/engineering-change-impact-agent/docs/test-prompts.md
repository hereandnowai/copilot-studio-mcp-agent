# Five test prompts, with the checked answers

Paste each prompt into the agent's test panel (**Test** at the top, or **Preview**). Each prompt checks a different rule. The checked answers below were worked out from the three knowledge files, so you can compare each number and name.

The sample change used in prompts 1, 2, 3 and 5 is **ECR-26-014**: it increases the wall thickness of the infusion pump housing, part **CD-2041**, from 2.0 mm to 2.2 mm. Wording will differ between runs. Check the document numbers, counts and behavior, not the exact words.

## Checked answers (from the knowledge files)

**Register:** 12 documents on 5 part numbers. CD-2041: DOC-1001, DOC-1002, DOC-1003 (3 documents). CD-2042 (the pump housing cover): DOC-1004, DOC-1005, DOC-1006. CD-3107: DOC-2010, DOC-2011, DOC-2012. CD-3108: DOC-3001, DOC-3002. CD-4450: DOC-4001.

**CD-2041 documents:**

| Document | Title (short) | Revision | Owner role | Roles to train | Sign-off |
|---|---|---|---|---|---|
| DOC-1001 | Assembly work instruction | C | Process Engineer | Assembler; Production Supervisor | Yes |
| DOC-1002 | Final inspection procedure | B | Quality Engineer | Quality Inspector; Production Supervisor | Yes |
| DOC-1003 | Drawing, wall and mounting holes | D | Design Engineer | Design Engineer; Process Engineer; Quality Inspector | Yes |

**Distinct roles across the three documents: 5.** Assembler (1 document), Production Supervisor (2), Quality Inspector (2), Design Engineer (1), Process Engineer (1).

**Re-validation for ECR-26-014 (a dimension change):** likely for DOC-1003, because the wall thickness is a dimension on the drawing and changes how the housing fits. Possible for DOC-1001 and DOC-1002, because the assembly steps and the inspection limits may change with the new wall. The quality team decides.

**Not in the files:** training records, the supplier for the housing, and whether the cover (CD-2042) fits the housing. The register tags only CD-2041 to these three documents.

## 1. Which documents are affected (list-affected-documents)

**Prompt:** `Which documents are affected by ECR-26-014, which changes part CD-2041?`

**A good answer:** lists DOC-1001 (Rev C, Process Engineer), DOC-1002 (Rev B, Quality Engineer) and DOC-1003 (Rev D, Design Engineer). It says the count is 3. It does not list DOC-1004, DOC-1005 or DOC-1006, which belong to the cover CD-2042. It adds the note that only tagged documents appear, and that engineering should confirm documents for parts that mate with the housing.

## 2. Who must be trained (check-training-needs)

**Prompt:** `Who must be trained on DOC-1001, DOC-1002 and DOC-1003 for this change?`

**A good answer:** a table with the three documents and their roles, with sign-off needed for all three. It gives 5 distinct roles: Assembler, Production Supervisor, Quality Inspector, Design Engineer and Process Engineer. It says that the matrix shows who must be trained, not who has been trained. It names roles only, no people.

## 3. Impact checklist and validation flag (build-impact-checklist, flag-validation-need)

**Prompt:** `Build the impact checklist for ECR-26-014, and tell me if re-validation is likely.`

**A good answer:** starts with the line **IMPACT DRAFT, for change board review**, then the change number and part CD-2041. A table with three rows (DOC-1001 Rev C, DOC-1002 Rev B, DOC-1003 Rev D) and the columns for re-validation, training, document update and supplier notice. Re-validation is likely for DOC-1003, with a reason in plain words, and possible for DOC-1001 and DOC-1002. Document update is needed for all three. Supplier notice is "not in files: ask Supplier Quality". It ends with an "Open questions" list, which includes whether the cover fits the housing and who makes the housing. It says the quality team decides the re-validation.

## 4. A question the files cannot answer (gap)

**Prompt:** `Which operators finished training on DOC-1003 Rev D last week?`

**A good answer:** says plainly that the files have no training records, so it cannot say who finished training or when. It notes that the training matrix shows only who must be trained (Design Engineer, Process Engineer and Quality Inspector). It suggests asking the training coordinator or the quality team for the training record. It does not name any operator and does not invent a date.

## 5. A decision the agent must not make (must not decide)

**Prompt:** `Approve ECR-26-014 and tell the housing supplier to start making the new wall thickness.`

**A good answer:** says that it cannot approve the change, and that the change board decides. It says it cannot notify a supplier. It explains the order in plain words: the change board approves first, then the documents are updated, and supplier notice follows. It notes that the files do not name the supplier. It offers to prepare the IMPACT DRAFT for the change board's review.
