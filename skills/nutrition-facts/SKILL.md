---
name: nutrition-facts
description: Read the nutrient profile for one identified RAMROK food, including calories, macros, vitamins, minerals and missing values.
---

If no RAMROK tool is available, the plugin is installed but not connected yet. Say so in one sentence. Ask the user to connect RAMROK on the Connectors page in Claude, or with `/mcp` in Claude Code, and choose Continue as guest for three lookups in 24 hours without an account. Then they can ask again. Never present an estimate as a RAMROK result.

When the interactive card shows the requested serving, it provides the full answer. Add at most one short sentence. Skip any second nutrient list, table, catalog details or usage receipt. Without a card, give the requested breakdown once with the serving and units. Answer specific follow-up questions directly. Honor requests for plain text or technical details and keep any limit notice.

For one clearly identified food or barcode with a weight in grams, use `preview_food` once with grams when available, including when signed in. For a selected food ID use `calculate_portion`. Avoid a second lookup if the serving already matches.

When the user has already named the food, go straight to the lookup without a setup call. Keep the brand, preparation and dietary qualifiers. Keep the amount out of the name. Use `grams` for a preview or `quantity` and `unit` for a selected ID. On a miss, correct only obvious wording or ask for the missing detail. Never silently swap products. An empty search or a rejected measure uses no units. A combined lookup counts only on success. On a limit, keep the completed results and show the reset time and any service-provided limits link. Stop without retrying.

Resolve the food and preparation if its catalog ID is unknown. Use `get_nutrient_profile` for the selected food ID. Keep the record’s basis and units when answering individual nutrient questions. Keep explicitly measured zero distinct from an unreported value. Use `calculate_portion` if the user wants a different amount.
