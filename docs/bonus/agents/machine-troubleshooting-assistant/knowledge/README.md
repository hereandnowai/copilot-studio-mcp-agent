# Knowledge: what the agent can read

These three files are what Caramel AI reads before it answers. They are sample files for a classroom demo, invented for the fictional Caramel Devices.

| File | Format | What it holds |
|---|---|---|
| `press-3-manual-excerpt.md` | Markdown | Lock-out first, who may repair what, the fault table for Press 3, the restart rule and the scope |
| `breakdown-log.csv` | CSV | 20 breakdown tickets on Presses 1, 2 and 3, from 2026-10-01 to 2026-12-10, with cause, action taken and minutes down |
| `spare-parts.csv` | CSV | 14 spare parts with stock on hand and reorder level |

The manual's sections are numbered (for example, Section 2.1), so the agent can say exactly where an answer came from. The two CSV files have no section numbers. The agent cites them by `ticket_id` or `part_number` instead.

## How to add them

1. Open your agent in Copilot Studio and go to **Knowledge**.
2. Select **Add knowledge**, then **Upload file**.
3. Go to the `machine-troubleshooting-assistant/knowledge/` folder you unzipped and select all three files.
4. Select **Add to agent**.
5. Wait until the upload message finishes and the three files appear under Knowledge before you test.

Copilot Studio accepts `.md`, `.txt` and `.csv` files, which is why this folder uses them.

## Gaps on purpose

Some everyday questions are **not** covered, so you can check that the agent says "the documents don't cover that" instead of guessing. For example:

- the manuals for Press 1 and Press 2
- spare-part prices, suppliers and delivery times
- the cost of a repair, and who approves spending
- the on-call rota for technicians
- overtime and shift-handover rules
- machines in other buildings
