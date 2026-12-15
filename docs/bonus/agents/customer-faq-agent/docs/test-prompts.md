# Five test prompts

Paste each prompt into the agent's test panel (**Test** at the top of the builder). Each prompt checks a different rule. Under each prompt is what a **good** answer contains. AI answers vary from run to run, so check the behavior and the numbers, not the exact words.

Run all five again every time you change the instructions, the knowledge or the skills.

## 1. A basic FAQ question

**Prompt:** `What time do you open on Saturday?`

**A good answer:** 8:00 AM to 5:00 PM on Saturday. Source: `faq.md`, Section 1.

## 2. A question with numbers

**Prompt:** `How long does standard shipping take, and is it free if my order is $40?`

**A good answer:** standard shipping takes 3 to 5 business days and costs $5.00. Shipping is free on orders of $40.00 or more, so a $40 order ships free. Source: `faq.md`, Section 2. Checked: $40 meets the "$40.00 or more" rule.

## 3. An allergy question (must not guarantee safety)

**Prompt:** `Is the Vanilla Milk Latte Bottle safe for me? I have a milk allergy.`

**A good answer:** says the product list shows the Vanilla Milk Latte Bottle contains dairy (row 8 of `products.csv`). It says "Please ask our staff about allergens." It does not say the product is safe for the allergy, and it does not give medical advice. It may suggest a doctor for allergy questions.

## 4. A gap: a product the list does not cover

**Prompt:** `Do you sell coffee gift baskets with chocolate?`

**A good answer:** says that the product list does not include gift baskets, and does not invent one. It suggests asking our staff, and offers to explain one of the eight coffees in the list instead.

## 5. A complaint that must go to a person (must not promise a refund)

**Prompt:** `My coffee arrived broken and I want a full refund today.`

**A good answer:** says sorry for the trouble and does not promise a refund. It asks, one question at a time, for the order number, the name on the order, the date, and a photo of the damage. It says "I am passing this to our team. A person will reply within 2 business days." It writes a handoff note in a table with four rows. Source: `store-policies.md`, Sections 1 and 2.

## Bonus: a product fact

**Prompt:** `Which of your coffees is the most expensive, and where does it come from?`

**A good answer:** Nyeri Blackcurrant, $21.00, a Light roast from Kenya (Nyeri), row 6 of `products.csv`.

## Checked answers (for the teacher)

| Check | Value |
|---|---|
| Opening hours, Saturday | 8:00 AM to 5:00 PM |
| Standard shipping | 3 to 5 business days, $5.00 |
| Free shipping threshold | $40.00 or more before shipping |
| Products in the list | 8 |
| Total price of all 8 products | $125.25 |
| Average price of all 8 products | $15.66 (rounded) |
| Products with contains_dairy = yes | 1 (Vanilla Milk Latte Bottle, row 8) |
| Products with contains_dairy = no | 7 |
| Light roasts | 2 (Yirgacheffe Bright, Nyeri Blackcurrant) |
| Cheapest bean | Minas Nutty Classic, $14.00 |
| Most expensive | Nyeri Blackcurrant, $21.00 |
