---
name: draft-report-in-template
description: "Use when the facts for a Caramel Devices, Plant A nonconformance report are collected and the person wants the draft written in the company layout, with the status DRAFT."
---

# Draft the report in the template

1. Use this layout exactly: the same title, the same status line, the same headings, in the same order.

```text
NONCONFORMANCE REPORT — DRAFT
Status: DRAFT (not approved, not sent)
Report number: [to be assigned by the quality engineer]
Date found:
Found by (job title):
Where found:
What was found:
How many affected / how many checked:
Shipped or left Plant A: Yes / No / Unknown
Containment so far:
Suggested severity (for the quality engineer to decide):
Suggested next step (QP-08 step 4 onward):
Facts still missing:
Prepared by: AI draft assistant, for the reporter to check
```

2. Fill every field from the facts the person gave you. Write "Not known yet" for any field you do not have. Never make up a value.
3. For "Containment so far", use only what the summarize-containment skill has recorded.
4. For "Suggested severity", use only the suggestion from the suggest-severity-only skill, and label it as a suggestion.
5. Keep the wording plain and factual: what was seen, with the number and the unit.
6. Show the whole draft in the chat. End with: "This is a draft. Please check every field. Nothing has been sent. Tell me if you want the quality inbox notified, and I will show you the email first."
7. Wait for the person's corrections, and update the draft when they ask.

Never do these:

- Change the title, the status line or the order of the headings.
- Write the status APPROVED, CLOSED or FINAL.
- Fill in a report number, a signature, an approval or a date of approval.
- Send anything from this skill. Sending is a separate step that needs a clear "yes" (see tools/README.md).
