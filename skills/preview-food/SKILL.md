---
name: preview-food
description: Look up a food or barcode as a guest and show nutrition for the requested serving.
---

If no RAMROK tool is available, the plugin is installed but not connected yet. Say so in one sentence. Ask the user to connect RAMROK on the Connectors page in Claude, or with `/mcp` in Claude Code, and choose Continue as guest for three lookups in 24 hours without an account. Then they can ask again. Never present an estimate as a RAMROK result.

When preview_food is available for a guest, use it once per requested food. Send a name or an exact barcode, keeping leading zeros. Include grams in the same lookup. For a comparison use the same weight for both foods.

When the interactive card shows the requested serving, it provides the full answer. Add at most one short sentence. Skip any second nutrient list, table, catalog details or usage receipt. Without a card, give the requested breakdown once with the serving and units. Answer specific follow-up questions directly. Honor requests for plain text or technical details and keep any limit notice.

Include previewsRemaining once, counting what is visible on the card. Keep missing values distinct from zero. A miss uses no preview. Check the spelling or exact digits before trying a different query. Keep the brand, preparation and dietary qualifiers. Give the last successful result in full before explaining any limit. If a later request reaches the limit, explain how to reconnect in Claude and sign in. Keep credentials in the connection window.
