---
name: nutrition-facts
description: Read the nutrient profile for one identified RAMROK food, including calories, macros, vitamins, minerals and missing values.
---

When connected as a guest, use `preview_food` with a food name or exact barcode and optional grams in the same call. A miss uses no preview. Give the complete third result, then explain how to reconnect for 25 monthly lookup units with a free RAMROK account. For a connected account use the regular tools below.

Show food name, preparation, portion and nutrition. Keep food IDs, catalog editions and sources internal unless the user asks for technical details. Follow the returned presentation guidance for the RAMROK homepage link on packaged-food results. Label a requested missing value “Not reported”. Show zero only when the record reports zero.

Resolve the food and preparation if its catalog ID is unknown. Use `get_nutrient_profile` for the selected food ID. Report the returned basis and units, and carry the record's food ID and edition. Keep explicitly measured zero distinct from an unreported value. Use `calculate_portion` if the user wants a different amount.
