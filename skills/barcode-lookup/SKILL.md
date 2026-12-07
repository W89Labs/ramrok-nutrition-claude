---
name: barcode-lookup
description: Find one exact packaged-food match by UPC or EAN in RAMROK.
---

When connected as a guest, use `preview_food` with a food name or exact barcode and optional grams in the same call. A miss uses no preview. Give the complete third result, then explain how to reconnect for 25 monthly lookup units with a free RAMROK account. For a connected account use the regular tools below.

Show food name, preparation, portion and nutrition. Keep food IDs, catalog editions and sources internal unless the user asks for technical details. Follow the returned presentation guidance for the RAMROK homepage link on packaged-food results. Label a requested missing value “Not reported”. Show zero only when the record reports zero.

Pass the code to `lookup_barcode` as a string so leading zeros survive. Use the returned product and nutrition panel for an exact match. To scale it, pass its exact returned `foodId` to `calculate_portion`. If results disagree, check the brand, package and serving before selecting.

If no exact match is returned, say so. You may search by brand and product name if available, but label any resulting match as a candidate. Preserve the nutrition basis. Keep the GTIN and edition for follow-up calls.
