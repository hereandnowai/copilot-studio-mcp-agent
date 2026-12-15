# Caramel AI Customer FAQ Assistant

**HERE AND NOW AI** · AI is Good · hereandnowai.com

**Answer a small coffee shop's customer questions from its own FAQ, its policies and its product list, and know when to hand a complaint to a person.** This folder holds everything you upload to Microsoft Copilot Studio to build **Caramel AI Customer FAQ Assistant**, for a fictional shop called **Maple Coffee Roasters**: the instructions, three knowledge files, four skills, and a guide to an optional handoff tool. The agent answers the everyday questions, cites the section it used, never promises a refund, and always says "please ask our staff about allergens."

> Sample data notice: Maple Coffee Roasters, its prices, its hours, its policies, its products and the email address example.com are all invented for a classroom demo. They are not a real shop. Do not paste real customer names, card numbers or order details into the demo.

## The four building blocks

Think of the agent as a friendly shop assistant on their first day, who knows the FAQ card by heart and calls a manager for anything unusual.

| Building block | The everyday picture | In this folder |
|---|---|---|
| **Instructions** | The job description and house rules for the shop counter | [instructions/agent-instructions.md](instructions/agent-instructions.md) |
| **Knowledge** | The FAQ card, the policy binder and the product list behind the counter | [knowledge/](knowledge/): FAQ, store policies and products |
| **Skills** | Routines, like answering a shipping question or passing on a complaint | [skills/](skills/): four `SKILL.md` files |
| **Tools** | Access to other systems, like a staff inbox | None in class: [tools/README.md](tools/README.md) describes an optional handoff |

## Folder map

```text
customer-faq-agent/
├── README.md                      you are here
├── instructions/
│   └── agent-instructions.md      paste into the Instructions box
├── knowledge/
│   ├── faq.md
│   ├── store-policies.md
│   ├── products.csv
│   └── README.md
├── skills/
│   ├── answer-from-faq/SKILL.md
│   ├── explain-a-product/SKILL.md
│   ├── escalate-complaint-to-a-person/SKILL.md
│   ├── draft-reply-email/SKILL.md
│   └── README.md
├── tools/
│   └── README.md                  no tools in class, and an optional handoff
└── docs/
    ├── build-steps.md             the build in numbered steps
    └── test-prompts.md            five prompts, with checked answers
```

## Build it in about 20 to 30 minutes

1. Get the `customer-faq-agent` folder from the course download and keep it open.
2. Sign in at [copilotstudio.microsoft.com](https://copilotstudio.microsoft.com) with a work or school account.
3. Select the **Agent** card and name the agent `Caramel AI Customer FAQ Assistant`.
4. Paste [instructions/agent-instructions.md](instructions/agent-instructions.md) into **Instructions**, then select **Save**.
5. Remove any default tool or knowledge source the new agent comes with.
6. Upload the three knowledge files (not the README) with **Add knowledge**.
7. Upload the four skills, one `SKILL.md` at a time, with **Upload a skill**.
8. Save, then test with the five prompts in [docs/test-prompts.md](docs/test-prompts.md).

Every step, with the exact labels, is in [docs/build-steps.md](docs/build-steps.md).

## Honest limits

- **A trial can build and test, but not publish.** To put the assistant on a real website, your organization needs the right Copilot Studio license. Check Microsoft's current terms.
- **The agent knows only the FAQ and the product list.** It does not know today's stock, current discounts, order tracking or the real shop's details.
- **It cannot check allergens.** It repeats what the product list says and sends allergy questions to the staff. It never says a product is safe for an allergy.
- **It never decides a refund.** Refunds and exceptions go to a person.
- **Answers can still be wrong.** Test every answer against the FAQ before a real customer sees it.
- **Don't put card numbers, passwords or personal details in the chat.**
- Copilot Studio's screens change from time to time. If a label looks different, look for the closest match.

## Adapt it

Replace the shop name, the FAQ, the policies and the products with your own. Keep the section numbers and the allergen line, change the staff address in the policies, and then run the five test prompts again.

## HERE AND NOW AI

Website: [hereandnowai.com](https://hereandnowai.com) · Email: [info@hereandnowai.com](mailto:info@hereandnowai.com)
