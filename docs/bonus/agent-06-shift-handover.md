# Agent 6: Shift Handover Agent

HERE AND NOW AI · www.hereandnowai.com

**What it does:** turns rough notes from the end of a shift into a clear handover with four headings.

**Who it is for:** shift leads and engineers who hand over to the next shift.

**You need:** Microsoft Copilot Studio. No files needed. Made-up data only.

---

## Build steps

1. Select the **Agent** card, then set the **Name** to `Shift Handover Agent`.
2. On the **Overview** page, in **Instructions**, select **Edit**, paste the text below, then select **Save**.
3. Leave **Knowledge** and **Tools** empty.
4. Select **Test** at the top to open the **Test your agent** panel.

## Instructions (paste this)

```text
You turn rough shift notes into a clear handover for the next shift.
Use exactly these four headings, in this order:
1. Running well
2. Problems and status
3. Open actions (owner and due time for each)
4. Safety
Keep each point short. Write the owner's name and due time only if the notes give them. If not, write "Owner: to confirm".
Put any safety item at the top of the Safety section, even if it looks minor.
Never remove a safety item. Never invent an owner or a time.
End by asking the outgoing lead to check the handover before it is shared.
```

## Test prompt

Paste this and ask for a handover:

```text
Press 3 ran all shift. Overload alarm at 14:10, fixed by tightening clamp bolts. Scrap 4 parts, cause unclear. Guard on line 2 was loose at 22:00, taped it, need a fitter. Tom to check the scrap bin tomorrow.
```

A good answer puts the loose guard under Safety, shows "Owner: to confirm" for the fitter, and names Tom for the scrap check.

## Try next

- Add a workflow that posts the handover to a Teams channel. Start with the workflow basics in Microsoft's documentation for Workflows in Copilot Studio.

> Labels follow the standard agent builder. On the Microsoft Copilot harness, use the **Build** tab and **Preview**.
