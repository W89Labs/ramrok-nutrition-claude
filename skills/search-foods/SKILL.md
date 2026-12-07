---
name: search-foods
description: Find foods in RAMROK by name, brand or preparation. Use for name queries such as chicken or a named packaged product.
---

When connected as a guest, use `preview_food` with a food name or exact barcode and optional grams in the same call. A miss uses no preview. Give the complete third result, then explain how to reconnect for 25 monthly lookup units with a free RAMROK account. For a connected account use the regular tools below.

Show food name, preparation, portion and nutrition. Keep food IDs, catalog editions and sources internal unless the user asks for technical details. Follow the returned presentation guidance for the RAMROK homepage link on packaged-food results. Label a requested missing value “Not reported”. Show zero only when the record reports zero.

Call `search_foods` with the user's food name. Use brand or preparation if supplied. Use the full request to select a compatible preparation. Rephrase a search if necessary while keeping the stated food, brand and preparation. A suitable plain reference can be used with a stated assumption. Ask one question only when credible alternatives would materially change the answer and the conversation does not distinguish them.

Use `get_food` only when the chosen result needs more detail. To scale the match, pass its exact returned `foodId` to `calculate_portion`. For an exact barcode use `lookup_barcode`. Search the full catalog by default and carry the chosen food ID, edition and basis.
