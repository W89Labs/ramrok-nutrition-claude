---
name: preview-food
description: Look up a food or barcode as a guest and show nutrition for the requested serving.
---

If no RAMROK tool is available, the plugin is installed but not connected yet. Say so in one sentence. Ask the user to connect RAMROK on the Connectors page in Claude, or with `/mcp` in Claude Code, and choose Continue as guest for three lookups in 24 hours without an account. Then they can ask again. Never present an estimate as a RAMROK result.

When preview_food is available for a guest, use it once per requested food. Send a name or an exact barcode, keeping leading zeros. Include grams in the same lookup. For a comparison use the same weight for both foods.

When the interactive card shows the requested serving, it provides the full answer. Add at most one short sentence. Skip any second nutrient list, table, catalog details or usage receipt. Without a card, give the requested breakdown once with the serving and units. Answer specific follow-up questions directly. Honor requests for plain text or technical details and keep any limit notice.

For guests, use the latest `previewsRemaining` from the service. Count what the card already shows. At zero, keep the last result visible and stop. If the next step is missing, explain how to reconnect RAMROK in Claude’s Connectors page or via `/mcp` in Claude Code, sign in and approve access. Creating an account alone does not connect it.

For a signed-in user, one successful `preview_food` lookup of a food or barcode uses 1 unit, with or without grams. A successful `search_foods` list uses 1 unit. When it returns `includedLookup`, one successful `get_food` or `calculate_portion` for one returned food is included on the same connection before `expiresAt` (30 minutes), even if the search used the last unit. Further foods or servings cost a unit each. Separate API calls have their own prices.

Use only granted tools, one lookup at a time. Show the returned notice once, in the card or in text, and keep completed results. Follow `nextStep` privately. On 403, suggest reconnecting only for missing permission on an eligible plan. A connection change cannot add a feature excluded by the plan. On 429, including `lookupStatus` set to `blocked`, stop further lookups for this request. For `rate_limit` give the wait in seconds. For `monthly_quota` keep the reset time and any returned `limitsUrl` once. Never retry automatically, guess a balance or invent missing results.

Keep missing values distinct from zero. A miss uses no preview. Check the spelling or exact digits before trying a different query. Keep the brand, preparation and dietary qualifiers. Keep credentials in the connection window.
