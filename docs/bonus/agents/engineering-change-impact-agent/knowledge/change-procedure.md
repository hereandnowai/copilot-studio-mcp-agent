# How an engineering change is handled at Caramel Devices

> Sample procedure for a classroom demo, Caramel Devices (a fictional medical device manufacturer). It is simplified. A real company's quality system sets the real rules.

## 1. Why a procedure exists

Picture a family recipe card. You swap sugar for honey. Now the recipe card must change, the cooks must learn the new step, the taste test must be repeated, and the shop that sells the honey must know the new order size. Miss one of these and the dish changes without anyone meaning it to.

An **engineering change request (ECR)** is the written request to change a part, a drawing, a process or a document. Each ECR has a number, such as ECR-26-014.

## 2. The steps of an ECR

| Step | What happens | Who does it |
|---|---|---|
| 1. Raise | Write what changes, why, and which part numbers are involved | Requester (any engineer or production lead) |
| 2. Assess impact | List the affected documents, the training and the checks | Document owners, using the impact checklist |
| 3. Classify | Set the approval level: Minor, Major or Critical (section 4) | Engineering manager |
| 4. Review | Review the impact and decide | Change board |
| 5. Update documents | Release a new revision of each affected document | Document owners |
| 6. Validate | Test to show the changed part still works as intended | Quality engineer and test engineer |
| 7. Train | Train the listed roles on the new revision before they use it | Production supervisor |
| 8. Notify suppliers | Tell each supplier affected by the change, in writing | Supplier quality engineer |
| 9. Close | File the evidence and close the request | Quality engineer |

No changed part is made for production before step 4 approves it.

## 3. Approval levels

- **Minor:** a small change that does not affect fit, function, material or how the part is made. The engineering manager approves.
- **Major:** a change to a dimension, a material, a process setting or a supplier. The change board approves.
- **Critical:** a change that could affect how the device works or the safety of the patient or user. The change board approves, and the quality head and the regulatory specialist also sign off.

The engineering manager proposes the level. The change board confirms it.

## 4. The four checks

Every ECR is checked for these four things. The impact checklist shows which ones are likely or possible.

1. **Re-validation.** Test again to show that the changed part still works. It is likely when a dimension, material, process setting, software or supplier changes. Everyday example: a thicker wall can change how two parts fit together, so the fit test is repeated. The quality team decides the scope of the testing.
2. **Training.** The roles who use a changed document are trained on the new revision before they use it. Everyday example: the assemblers learn a new step before the new instruction goes to the line.
3. **Document update.** Every document in the impact list gets a new revision, and the old revision is withdrawn. Everyday example: the drawing, the work instruction and the inspection procedure change together, so no one works from an old page.
4. **Supplier notice.** Each supplier that makes or supplies the part is told in writing, with the new revision and the date it applies. Everyday example: a supplier that molds the housing needs the new wall thickness before it sets up its tools.

## 5. Who does what with this agent

The agent drafts the lists. It does not approve, sign off, release or send anything. The change board, the quality team and the document owners make those decisions.
