# Reason codes: what each loss means

> Sample data for a classroom demo, Caramel Devices (a fictional medical device manufacturer). The reasons and owners are invented for the demo.

Every row in `losses-log.csv` has exactly one reason from this list. Use the reason that matches the main cause the shift lead wrote down. If no reason fits well, the shift lead picks the closest one and the team lead reviews it at the weekly meeting.

## 1. Machine fault

- **What it means:** a machine stopped or ran badly because it broke down, jammed, or failed its own self-check.
- **Everyday picture:** a car that stops on the road with the engine warning light on.
- **Owner:** Maintenance lead.

## 2. Material shortage

- **What it means:** the line stood still because a part, sheet or label had not reached the station when it was needed.
- **Everyday picture:** a cook who waits for eggs because the delivery has not come yet.
- **Owner:** Materials planner.

## 3. Changeover delay

- **What it means:** time lost when the line switches from one product to another, for example new settings, new tools or a cleaning step.
- **Everyday picture:** switching a kitchen from baking bread to baking cakes: clean the bowls, change the pans, check the oven.
- **Owner:** Production engineer.

## 4. Tooling wear

- **What it means:** a mold, cutter or holding fixture wore out or drifted, so parts came out wrong or the tool had to be swapped.
- **Everyday picture:** a cookie cutter with dull edges that makes lumpy shapes.
- **Owner:** Tooling engineer.

## 5. Quality hold

- **What it means:** the line stopped, or parts were set aside, while quality staff checked them, or a measurement was outside its limits.
- **Everyday picture:** a restaurant holding a pot of soup until the taste test is done.
- **Owner:** Quality engineer on shift.

## 6. Staffing gap

- **What it means:** the line could not run because no trained person was at a station, for example because of an absence or a break that ran late.
- **Everyday picture:** a bus that cannot leave because the driver has not arrived.
- **Owner:** Shift supervisor.

## 7. How to read the log

1. Each row is one loss event: one line, on one day, for one reason.
2. **Downtime minutes** is the time the line stood still for that event.
3. **Scrap parts** is the number of parts made and thrown away because of that event. A zero means no scrap.
4. The log covers 30 November to 11 December 2026, which is two weeks, on three lines: Line 1, Line 2 and Line 3.
5. The log does not store totals. Totals are the sums of the rows, so add the rows to get them.
