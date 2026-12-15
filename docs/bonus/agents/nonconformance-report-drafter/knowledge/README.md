# Knowledge: the rule book on the desk

These four sample files are what Caramel AI Nonconformance Report Drafter reads before it answers. They are written for Caramel Devices, Plant A, as a classroom example.

> Sample documents for a classroom demo, for a fictional medical device manufacturer. They are not real procedures. All time limits, roles, approvals and numbers are invented, and all email addresses use example.com.

| File | Format | What it covers |
|---|---|---|
| `01_QP-08_nonconformance-procedure.md` | Markdown | The eight-step nonconformance procedure, the roles and where the report lives |
| `02_severity-classification.md` | Markdown | Minor, major and critical, with everyday comparisons and examples, and how to decide between levels |
| `03_disposition-options.md` | Markdown | Hold, rework, use as is, scrap and return to supplier, with who approves each |
| `04_example-report_INVENTED.md` | Markdown | One filled-in example report, clearly invented, in the draft layout |

Every rule has a document number and a step, annex or section number, so the agent can tell you exactly where an answer came from.

## How to add them

1. Open your agent in Copilot Studio and go to the **Overview** page.
2. In the **Knowledge** section, select **Add knowledge**, then **Upload file**.
3. Select the four files from the `knowledge` folder you unzipped (`nonconformance-report-drafter/knowledge/`).
4. Select **Add to agent**.
5. Wait until the upload message finishes and the four files appear under Knowledge before you test.

Copilot Studio accepts `.md` and `.txt` files. If a file is refused, save it as plain text in UTF-8 and try again. (Closest match if your screen differs.)

## Gaps on purpose

The agent must say "Our documents don't cover that" for questions like these, instead of guessing:

- Deadlines for reporting to a regulator, or to a customer, outside the internal timing in QP-08.
- Customer complaints, returns or field-safety reports.
- The real quality system's report numbers, and the real quality inbox address.
- Supplier names, supplier contracts or supplier quality scores.
- Who is on duty this week, or the names of the people in each role.
- Lot shipping records. The agent knows only what the person reports.
- Signatures, approvals or sign-off dates. The agent never signs for anyone.
- Procedures for products other than housing HS-220 and Press P-4.
