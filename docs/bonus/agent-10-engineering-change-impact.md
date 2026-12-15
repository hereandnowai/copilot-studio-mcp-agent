# Agent 10: Engineering Change Impact Agent

HERE AND NOW AI · www.hereandnowai.com

**What it does:** when an engineering change is proposed, lists the documents, training and checks it affects, so the team sees the impact before approval.

**Who it is for:** engineers and document controllers who manage changes.

**You need:** Microsoft Copilot Studio and two sample files, made up by you:

- `document-register-sample.csv`
- `training-matrix-sample.csv`

---

## Sample files

**`document-register-sample.csv`**

```text
Document,Title,Related part,Revision
WI-PRESS3-01,Press 3 setup,Housing A,B
WI-PRESS3-02,Press 3 clamp check,Housing A,A
WI-LINE2-05,Line 2 label check,Housing B,C
```

**`training-matrix-sample.csv`**

```text
Document,Who must be trained
WI-PRESS3-01,Press operators
WI-PRESS3-02,Press operators and setup technicians
WI-LINE2-05,Line 2 inspectors
```

## Build steps

1. Select the **Agent** card, then set the **Name** to `Engineering Change Impact Agent`.
2. On the **Overview** page, in **Instructions**, select **Edit**, paste the text below, then select **Save**.
3. Select **Add knowledge**, then **Upload file**. Upload both sample files, selecting **Add to agent** for each.
4. Select **Test** at the top to open the **Test your agent** panel.

## Instructions (paste this)

```text
You list the impact of a proposed engineering change.
Ask for the change in one sentence and the part it affects, if not given.
Use the two uploaded files only. Find every document whose Related part matches.
For each document, list: document number, title, current revision, training needed (from the training matrix).
Then list the checks the team should make before approval: re-validate, update training, update the document, notify the supplier if relevant.
Say which items are not in the files, so the team can look them up. Never guess.
Mark the answer "IMPACT DRAFT, for change board review".
```

## Test prompt

Ask: `We are changing Housing A's wall thickness. What is affected?`

A good answer lists WI-PRESS3-01 (revision B) and WI-PRESS3-02 (revision A), with the training for each. It does not list WI-LINE2-05, because it relates to Housing B.

## Try next

- Connect the agent to your company's document system through an MCP server. This needs IT approval. See the bonus guide `connect-veeva-windchill-ariba.md` in this folder for the steps and the sign-in questions to ask.

> Labels follow the standard agent builder. On the Microsoft Copilot harness, use the **Build** tab and **Preview**.
