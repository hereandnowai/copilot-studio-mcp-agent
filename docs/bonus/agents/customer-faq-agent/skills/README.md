# Skills for Caramel AI Customer FAQ Assistant

A skill is a routine the agent was trained on, like a shop assistant who always knows what to do with a shipping question or a complaint. Each folder holds one `SKILL.md` file: a `name` and a `description` at the top, then the steps in plain English. The agent reads the description to decide when to use the skill.

**Add them one at a time:** open the agent, go to **Skills**, select the plus, choose **Upload a skill**, and pick one `SKILL.md` file from the folder you downloaded (for example `customer-faq-agent/skills/answer-from-faq/SKILL.md`). Repeat for each skill.

| Skill | When the agent uses it |
|---|---|
| [answer-from-faq](answer-from-faq/SKILL.md) | A customer asks about hours, shipping, returns, gift cards, changing an order, or allergens. |
| [explain-a-product](explain-a-product/SKILL.md) | A customer asks about one coffee in the product list. |
| [escalate-complaint-to-a-person](escalate-complaint-to-a-person/SKILL.md) | A customer is unhappy, or asks for a refund or an exception. The agent passes it to a person. |
| [draft-reply-email](draft-reply-email/SKILL.md) | Someone asks for an email reply. The agent drafts it, and sends only after a clear yes. |

Each skill ends with a **Never** list. Those lines stop the agent from promising refunds, guaranteeing allergen safety or sending anything without permission.
