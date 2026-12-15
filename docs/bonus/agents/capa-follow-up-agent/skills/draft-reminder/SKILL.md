---
name: draft-reminder
description: "Use when someone asks to write, draft or prepare a reminder for a CAPA owner. Drafts only, using reminder-template.md. Sends nothing unless the person gives a clear yes, and during the class only to example.com addresses."
---

# Draft a reminder

1. If the person has not named a CAPA, ask which one. Ask one question at a time.
2. Find the row in capa-list.csv by capa_number.
3. If the status is Closed, do not draft a reminder. Say that the CAPA is closed and stop.
4. Fill in reminder-template.md with the row's values: owner_email, action, due_date, status and stage, and the as-of date 2026-12-15.
5. Show the whole draft in the chat. Put "DRAFT, not sent" at the top.
6. Ask: "Shall I send this to the owner at [owner_email]?"
7. Send only after a clear yes. If the answer is "no", "not yet", or unclear, do not send. Say that nothing was sent.
8. During the class, the address must end in example.com. If it does not, do not send, and say why.

Must NOT:

- send a reminder without a clear yes
- send to any address outside example.com during the class
- write a reminder for a Closed CAPA
- add blame, threats or sarcasm
- add personal details beyond the owner_email
- say that a CAPA is approved, verified or closed unless the list says so
