# Agent 9: CAPA Follow-up Agent

HERE AND NOW AI · www.hereandnowai.com

**What it does:** in two parts. An agent answers "Which corrective actions are overdue?" from a list. A workflow runs each morning, finds the overdue actions and emails each owner a reminder.

**Who it is for:** quality engineers who track corrective and preventive actions (CAPA).

**You need:** Microsoft Copilot Studio, Copilot Credits (workflow runs use them, test runs included), a mailbox, and the sample file below.

---

## Sample file

Save this as `capa-list-sample.csv`:

```text
CAPA,Owner email,Action,Due date,Status
CAPA-101,owner.one@example.com,Update torque check sheet,2026-12-01,Open
CAPA-102,owner.two@example.com,Train operators on lock-out,2026-12-10,Open
CAPA-103,owner.three@example.com,Replace guard on line 2,2026-12-20,Closed
CAPA-104,owner.one@example.com,Add label check at station 2,2026-12-12,Open
```

Use `example.com` addresses so no real person receives mail while you test.

## Part A: the question agent

1. Select the **Agent** card, then set the **Name** to `CAPA Follow-up Agent`.
2. On the **Overview** page, in **Instructions**, select **Edit**, paste the text below, then select **Save**.
3. Select **Add knowledge**, then **Upload file**. Upload `capa-list-sample.csv` and select **Add to agent**.
4. Select **Test** at the top, then ask the test question.

## Instructions (paste this)

```text
You track corrective and preventive actions (CAPA) from the uploaded list.
Compare each Due date with today's date. An action is overdue if it is Open and its due date has passed.
List overdue actions in a table: CAPA, Owner email, Action, Due date.
Never change a status. You only report.
If today's date is not given, ask for it before you decide what is overdue.
Keep the answer short.
```

## Part B: the reminder workflow

1. Select **Workflows** on the left, then **New workflow**. Name it `CAPA Daily Reminder`.
2. Choose a schedule trigger. On your screen it may be called **Recurrence**. Set it to once a day at 07:00.
3. Add an action that reads the list, such as the SharePoint or Excel step for rows. Add a **Condition** step: Status is equal to Open, and Due date is before today.
4. Inside the condition, add **Send an email (V2)**. Set **To** to the owner email from the row, **Subject** to `Overdue CAPA: ` followed by the CAPA number, and the **Body** to the action text.
5. Select **Test**, then **Run** to check one run. Then select **Publish**.
6. Open **Activity** to check the run history.

## Test prompt

Ask: `Which CAPAs are overdue?`

On 15 December 2026, the answer should list CAPA-101 (due 1 Dec), CAPA-102 (due 10 Dec) and CAPA-104 (due 12 Dec). CAPA-103 should not appear, because it is Closed. If you test on a different day, the list changes with the date.

## Try next

- Add the list to a SharePoint library so it updates itself, instead of uploading a copy.

> Labels follow the standard agent builder and the workflow designer. The schedule and row-reading steps may be named differently on your screen; choose the closest match. Each run uses Copilot Credits.
