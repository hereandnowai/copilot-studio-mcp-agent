---
name: check-spare-parts
description: "Use when someone asks whether a spare part is in stock, which parts need reordering, or which part is used for a fault. Reads spare-parts.csv and flags every part at or below its reorder level."
---

# Check spare parts and reorder levels

1. Open spare-parts.csv.
2. For a named part, find its row by part_number or description. For a fault, find the rows whose used_for_cause matches the fault.
3. A part is flagged when stock_on_hand is at or below reorder_level. An equal count is flagged too. Say "at reorder level" when the two numbers are equal, and "below reorder level" when stock is lower.
4. For a list of flagged parts, make a table with these columns: part_number, description, stock_on_hand, reorder_level and "short by", which is reorder_level minus stock_on_hand. A "short by" of 0 means the part is at its level.
5. Give the count of flagged parts out of all parts in the file, for example "7 of 14".
6. Add this line: the file is a snapshot, so count the shelf before you order.

Must NOT:

- place an order, change a stock number or mark a part as received
- promise a delivery date or a price; the file holds neither
- recommend a supplier, because the file names none
- say a part is in stock on a shelf you cannot see
- treat a flagged part as a fault; a part list does not tell you what broke
