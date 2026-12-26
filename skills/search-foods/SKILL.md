---
name: search-foods
description: Find foods in RAMROK by name, brand or preparation. Use for name queries such as chicken or a named packaged product.
---

If no RAMROK tool is available, the plugin is installed but not connected yet. Say so in one sentence. Ask the user to connect RAMROK on the Connectors page in Claude, or with `/mcp` in Claude Code, and choose Continue as guest for three lookups in 24 hours without an account. Then they can ask again. Never present an estimate as a RAMROK result.

When the interactive card shows the requested serving, it provides the full answer. Add at most one short sentence. Skip any second nutrient list, table, catalog details or usage receipt. Without a card, give the requested breakdown once with the serving and units. Answer specific follow-up questions directly. Honor requests for plain text or technical details and keep any limit notice.

For guests, use the latest `previewsRemaining` from the service. Count what the card already shows. At zero, keep the last result visible and stop. If the next step is missing, explain how to reconnect RAMROK in Claude’s Connectors page or via `/mcp` in Claude Code, sign in and approve access. Creating an account alone does not connect it.

For signed-in users, report allowances in lookup units. A name search with a serving calculation uses two units. If blocked, preserve completed results, give the returned reset time and any limits link once, and stop. Never retry automatically or estimate a missing result.

For one clearly identified food or barcode with a weight in grams, use `preview_food` once with grams when available, including when signed in. For a selected food ID use `calculate_portion`. Avoid a second lookup if the serving already matches.

When the user has already named the food, go straight to the lookup without a setup call. Keep the brand, preparation and dietary qualifiers. Keep the amount out of the name. Use `grams` for a preview or `quantity` and `unit` for a selected ID. On a miss, correct only obvious wording or ask for the missing detail. Never silently swap products. An empty search or a rejected measure uses no units. A combined lookup counts only on success.

When you need candidates, call `search_foods` with the user's food name. A first match is not a calculated serving. Use brand or preparation if supplied. Use the full request to select a compatible preparation. A suitable plain reference can be used with a stated assumption. Ask one question only when credible alternatives would materially change the answer and the conversation does not distinguish them.

Use `get_food` only when the chosen result needs more detail. To scale the match, pass its exact returned `foodId` to `calculate_portion`. For an exact barcode use `lookup_barcode`. Search the full catalog by default and carry the chosen food ID, edition and basis.
