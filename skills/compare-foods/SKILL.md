---
name: compare-foods
description: Compare nutrients across two to six identified RAMROK foods on the same basis.
---

If no RAMROK tool is available, the plugin is installed but not connected yet. Say so in one sentence. Ask the user to connect RAMROK on the Connectors page in Claude, or with `/mcp` in Claude Code, and choose Continue as guest for three lookups in 24 hours without an account. Then they can ask again. Never present an estimate as a RAMROK result.

When the interactive card shows the requested serving, it provides the full answer. Add at most one short sentence. Skip any second nutrient list, table, catalog details or usage receipt. Without a card, give the requested breakdown once with the serving and units. Answer specific follow-up questions directly. Honor requests for plain text or technical details and keep any limit notice.

For guests, use the latest `previewsRemaining` from the service. Count what the card already shows. At zero, keep the last result visible and stop. If the next step is missing, explain how to reconnect RAMROK in Claude’s Connectors page or via `/mcp` in Claude Code, sign in and approve access. Creating an account alone does not connect it.

For signed-in users, report allowances in lookup units. A name search with a serving calculation uses two units. If blocked, preserve completed results, give the returned reset time and any limits link once, and stop. Never retry automatically or estimate a missing result.

As a guest, call `preview_food` once per food with the same weight in grams, 100 g by default, and compare only matching bases. Check `previewsRemaining` after each result. At zero, stop and name any missing foods. Never fill a gap with an estimate.

When signed in, resolve distinct food IDs and use `compare_foods`. Confirm preparation when plausible alternatives materially affect the comparison. Keep the same basis and units throughout the comparison. A missing value is unknown even when another food reports a measured zero. Keep any identifiers for follow-up tool calls.
