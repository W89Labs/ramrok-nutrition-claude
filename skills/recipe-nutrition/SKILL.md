---
name: recipe-nutrition
description: Sum nutrition across recipe ingredients or calculate totals and per-serving amounts for a measured recipe.
---

If no RAMROK tool is available, the plugin is installed but not connected yet. Say so in one sentence. Ask the user to connect RAMROK on the Connectors page in Claude, or with `/mcp` in Claude Code, and choose Continue as guest for three lookups in 24 hours without an account. Then they can ask again. Never present an estimate as a RAMROK result.

When the interactive card shows the requested serving, it provides the full answer. Add at most one short sentence. Skip any second nutrient list, table, catalog details or usage receipt. Without a card, give the requested breakdown once with the serving and units. Answer specific follow-up questions directly. Honor requests for plain text or technical details and keep any limit notice.

For guests, use the latest `previewsRemaining` from the service. Count what the card already shows. At zero, keep the last result visible and stop. If the next step is missing, explain how to reconnect RAMROK in Claude’s Connectors page or via `/mcp` in Claude Code, sign in and approve access. Creating an account alone does not connect it.

For signed-in users, report allowances in lookup units. A name search with a serving calculation uses two units. If blocked, preserve completed results, give the returned reset time and any limits link once, and stop. Never retry automatically or estimate a missing result.

Use `analyze_ingredients` to sum named ingredients with known quantities. Use `analyze_recipe` for servings and optional measured final yield. Check `get_catalog_capabilities` for the applicable tool when permission is uncertain. Explain missing access without invoking billing. If the connection doesn’t include the recipe tools, look up each ingredient with `preview_food` and its weight in grams, then add the reported values. Leave a total unknown when an ingredient doesn’t report that nutrient.

Identify each ingredient first and resolve it to a catalog `foodId`. Use weighed grams or a supported catalog serving for that ingredient. An ingredient with per-100-mL facts can be measured in milliliters, and if any input weight is unknown, report nutrition per serving and use the supplied final recipe weight if a serving weight is needed. Reuse quantities and preparations already provided. Rephrase the search or select a reasonable compatible reference before asking about a remaining material ambiguity. One request accepts up to 24 ingredient lines. For text answers, give totals, requested per-serving amounts and units. Preserve nutrients with incomplete ingredient coverage as unknown. A package ingredient list does not supply quantities for reconstructing a recipe.
