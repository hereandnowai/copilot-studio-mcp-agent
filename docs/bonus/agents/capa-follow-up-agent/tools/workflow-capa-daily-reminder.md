# Workflow: CAPA Daily Reminder

**What it does:** once a day, it finds CAPAs whose status is Open and whose due date is before the as-of date, and sends one reminder email to each owner. During the class it sends only to example.com addresses. Every label that could not be verified is marked "(closest match if your screen differs)".

**Read these two limits first:**

- **Each run uses Copilot Credits, and test runs also count.** Run it only when you need it, and turn it off after class.
- **It sends without asking each time.** The chat agent never does that. That is why the workflow has the two checks in steps 6 and 7, and why the class owner, not the students, turns it on.

**Data it reads:** the CAPA list as an Excel table with the same column names as `knowledge/capa-list.csv`: capa_number, owner_email, action, risk, opened_date, due_date, stage and status. Your class setup decides where the table lives.

## Steps

1. In the agent's builder, select **Workflows** in the left menu, then **New workflow**. Name it `CAPA Daily Reminder`. (Closest match if your screen differs.)
2. Add the trigger **Recurrence**. (Closest match if your screen differs.) Set the frequency to daily, and set the time your class chooses. The time follows the time zone shown in the workflow settings.
3. Add a variable named `as_of_date` and set it to `2026-12-15` for the class. In real use, this value would be the date of the run.
4. Add **Get rows** (closest match for reading an Excel table) and point it to the CAPA table.
5. Add **Apply to each** (closest match), so that the next steps run once for each row.
6. Inside the loop, add a **Condition** (closest match: "Condition" or "If yes/no"). The condition is true when **Status** is equal to `Open` **and** **due_date** is earlier than `as_of_date`. If it is false, the row ends there. A row due on `as_of_date` is not picked.
7. In the true branch, add a second **Condition**: **owner_email** ends with `@example.com`. If it is false, do not send. Add a note to the run result such as "skipped, not example.com".
8. In the true branch of step 7, add **Send an email (V2)** from Office 365 Outlook. Set:
   - **To:** owner_email
   - **Subject:** `Reminder: CAPA [capa_number] was due on [due_date]`
   - **Body:** the body text from `knowledge/reminder-template.md`, Section 2, with the row's values filled in. Do not include the "DRAFT, not sent" line; that line is for the chat only.
9. Select **Save**. Select **Test** and run the workflow once.
10. Open **Activity** to see the run. Check the results (see below).
11. Turn the workflow on only for the class. Use **Publish** only if your organization allows it.

## What to check after the test run

- Only rows with status Open and a due date before 2026-12-15 were picked. For the class list, expect **5 emails**: CAPA-2026-001, CAPA-2026-002, CAPA-2026-006, CAPA-2026-009 and CAPA-2026-012.
- No email was sent for a Closed row (CAPA-2026-003, CAPA-2026-007, CAPA-2026-010).
- No email was sent for CAPA-2026-004, which is due on 2026-12-15 and so is not overdue.
- Every email went to an example.com address.

## Stop switch

Before you leave class, turn the workflow off in **Workflows**. If a run was not expected, turn it off first, then check **Activity**.
