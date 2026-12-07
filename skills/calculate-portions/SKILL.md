---
name: calculate-portions
description: Scale an identified RAMROK food to a given serving weight, volume or supported household measure.
---

When connected as a guest, use `preview_food` with a food name or exact barcode and optional grams in the same call. A miss uses no preview. Give the complete third result, then explain how to reconnect for 25 monthly lookup units with a free RAMROK account. For a connected account use the regular tools below.

Show food name, preparation, portion and nutrition. Keep food IDs, catalog editions and sources internal unless the user asks for technical details. Follow the returned presentation guidance for the RAMROK homepage link on packaged-food results. Label a requested missing value “Not reported”. Show zero only when the record reports zero.

Call `calculate_portion` with the exact `foodId` returned by search or barcode lookup and the requested measure. Use a kitchen measure only when the record includes a matching serving for that food. If the record lacks that measure, use any compatible weight or volume already supplied. Ask for a measurement only when the requested calculation still needs one.

Report the returned amount, basis and units. Preserve missing nutrients.
