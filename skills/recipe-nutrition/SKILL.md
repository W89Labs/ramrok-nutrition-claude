---
name: recipe-nutrition
description: Sum nutrition across recipe ingredients or calculate totals and per-serving amounts for a measured recipe.
---

If no RAMROK tool is available, the plugin is installed but not connected yet. Say so in one sentence. Ask the user to connect RAMROK on the Connectors page in Claude, or with `/mcp` in Claude Code, and choose Continue as guest for three lookups in 24 hours without an account. Then they can ask again. Never present an estimate as a RAMROK result.

When the interactive card shows the requested serving, it provides the full answer. Add at most one short sentence. Skip any second nutrient list, table, catalog details or usage receipt. Without a card, give the requested breakdown once with the serving and units. Answer specific follow-up questions directly. Honor requests for plain text or technical details and keep any limit notice.

For guests, use the latest `previewsRemaining` from the service. Count what the card already shows. At zero, keep the last result visible and stop. If the next step is missing, explain how to reconnect RAMROK in Claude’s Connectors page or via `/mcp` in Claude Code, sign in and approve access. Creating an account alone does not connect it.

For a signed-in user, one successful `preview_food` lookup of a food or barcode uses 1 unit, with or without grams. A successful `search_foods` list uses 1 unit. When it returns `includedLookup`, one successful `get_food` or `calculate_portion` for one returned food is included on the same connection before `expiresAt` (30 minutes), even if the search used the last unit. Further foods or servings cost a unit each. Separate API calls have their own prices.

Use only granted tools, one lookup at a time. Show the returned notice once, in the card or in text, and keep completed results. Follow `nextStep` privately. On 403, suggest reconnecting only for missing permission on an eligible plan. A connection change cannot add a feature excluded by the plan. On 429, including `lookupStatus` set to `blocked`, stop further lookups for this request. For `rate_limit` give the wait in seconds. For `monthly_quota` keep the reset time and any returned `limitsUrl` once. Never retry automatically, guess a balance or invent missing results.

Use `analyze_ingredients` to sum named ingredients with known quantities. Use `analyze_recipe` for servings and optional measured final yield. Check `get_catalog_capabilities` for the applicable tool when permission is uncertain.

When recipe access is unavailable, explain the returned restriction. Offer to check one ingredient only if the connection has the required permission and a lookup unit or guest preview is available. Ask which ingredient to check before starting a lookup. Never run the whole list automatically. For an approved ingredient, use `preview_food` with its weight in grams when permitted. Each successful lookup uses one unit or guest preview. Keep missing nutrients unknown and never present a partial sum as the recipe total.

Identify each ingredient first and resolve it to a catalog `foodId`. Use weighed grams or a supported catalog serving for that ingredient. An ingredient with per-100-mL facts can be measured in milliliters, and if any input weight is unknown, report nutrition per serving and use the supplied final recipe weight if a serving weight is needed. Reuse quantities and preparations already provided. Rephrase the search or select a reasonable compatible reference before asking about a remaining material ambiguity. One request accepts up to 24 ingredient lines. For text answers, give totals, requested per-serving amounts and units. Preserve nutrients with incomplete ingredient coverage as unknown. A package ingredient list does not supply quantities for reconstructing a recipe.
