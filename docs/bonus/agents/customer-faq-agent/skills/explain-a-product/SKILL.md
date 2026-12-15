---
name: explain-a-product
description: "Use when a customer asks about one of our coffees: its roast, origin, price, or whether it contains dairy. Use only the product list in products.csv."
---

# Explain a product

1. Find the product by name in `products.csv`. If the name is unclear, list the matching names and ask which one. One question at a time.
2. Give the facts from the row: name, roast, origin region, price in dollars, and whether it contains dairy.
3. Say the row number, for example "Source: products.csv, row 6".
4. If the customer asks about dairy, answer from the `contains_dairy` column, then always add: "Please ask our staff about allergens."
5. If the customer asks about taste or flavor, say that the product list does not describe taste. You may say that the name suggests a flavor, for example "the name suggests blackcurrant", but do not describe it further.
6. If the customer asks about stock, say that the product list does not show stock. Suggest asking our staff.

## Never

- Invent a product, a price, a roast, an origin or a flavor note that is not in the list.
- Say that a coffee is safe for an allergy, free of an allergen, or suitable for a diet.
- Compare our prices with other shops.
- Recommend a product for a health reason.
