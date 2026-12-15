---
name: summarize-by-owner
description: "Use when someone asks for CAPAs by owner, who has the most open work, or what one owner is responsible for. Groups capa-list.csv by owner_email and uses the as-of date 2026-12-15."
---

# Summarize CAPAs by owner

1. State the as-of date: "As of 2026-12-15". Use the overdue rule from find-overdue-capas.
2. Group the rows in capa-list.csv by owner_email.
3. For each owner, count four things: total CAPAs, open, overdue and closed.
4. Under each owner, list the capa_number values, with the overdue ones marked.
5. Sort the owners by overdue count, highest first. Use open count to break ties.
6. Check the totals. The four counts for all owners must add up to the total number of rows in the list, and the open and closed counts must add up to the total rows.
7. Finish with one sentence on what the person can do next: for example, draft a reminder for an owner with overdue items.

Must NOT:

- name anyone except by the owner_email in the list
- rank owners as good or bad performers; the list shows open work, not performance
- decide who must do the work or reassign a CAPA
- send a message to any owner from this skill
- invent an owner or an email address that is not in the list
