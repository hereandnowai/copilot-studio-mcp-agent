# Knowledge: the FAQ card and policy binder behind the counter

These three files are what Caramel AI Customer FAQ Assistant reads before it answers. They describe a fictional shop, Maple Coffee Roasters, for a classroom demo.

> Sample material for a classroom demo. Maple Coffee Roasters, its hours, prices, policies and products are invented. The email address support@example.com is a reserved example address.

| File | Format | What it covers |
|---|---|---|
| `faq.md` | Markdown | Six numbered sections: opening hours, shipping, returns, gift cards, changing an order, and allergens and dairy |
| `store-policies.md` | Markdown | Four numbered sections: refund exceptions for a person, complaint steps, what the assistant never promises, and privacy |
| `products.csv` | CSV | Eight coffees with a row number, name, roast, origin region, price in dollars and whether the product contains dairy |

Every rule has a section number (for example, `faq.md`, Section 2), and every product has a row number, so the agent can tell a customer where its answer came from.

## How to add them

1. Open the agent in Copilot Studio and go to the **Overview** page.
2. Select **Add knowledge**, then choose **Upload file**.
3. Go to the `customer-faq-agent/knowledge` folder you downloaded and select the three files above. Do not upload this README.
4. Select **Add to agent**.
5. Wait until the upload message finishes and the three files appear under Knowledge, before you test.

## Gaps on purpose

These topics are not in the knowledge, so you can check that the agent says "please ask our staff" instead of guessing:

- stock levels and whether a coffee is in season
- current discounts and promotions
- order tracking numbers and delivery status
- wholesale prices
- coffee gift baskets and any product not in `products.csv`
