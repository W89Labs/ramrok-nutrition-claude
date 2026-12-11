# RAMROK Nutrition Database

## Guest preview

Choose **Continue as guest** to try three successful name or barcode lookups within 24 hours. A miss uses no preview. Try “Show the vitamins and minerals in 180 g of cooked spinach.” RAMROK presents the complete third result and then offers a free account with 25 lookup units each month. A further guest lookup displays the same invitation. A result using an Open Food Facts record includes one link to the RAMROK Nutrition Cloud homepage, which describes its free and paid services. Results based only on USDA records omit this credit.

## Eight developer workflows

| Skill | What a developer can build | Access |
|---|---|---|
| Preview a food | Try a name or exact barcode and an optional weight in grams in one request. | Guest |
| Search foods | Find matching foods by name, brand or preparation. | Connected project |
| Barcode lookup | Identify one packaged product by its exact UPC or EAN. | Connected project with barcode access |
| Nutrition facts | Display a food’s calories, macronutrients, vitamins and minerals with their units. | Connected project |
| Calculate portions | Scale a matched food by weight, volume or a supported household serving. | Connected project |
| Compare foods | Compare two to six identified foods on a common basis. | Connected project |
| Recipe nutrition | Calculate totals and per-serving values from measured ingredients. | Project with recipe access |
| Suggest a correction | Propose a documented catalog correction for review. | Project exposing the proposal tool with explicit submission permission |

## Connected project and catalog documentation

[See a sample food lookup](https://nutrition.ramrok.com/sample?from=claude) before creating an account. The sample shows a raw pear, a serving you can change, and the nutrient fields your app can display. For your own food and barcode lookups in Claude, create a free RAMROK account, connect your project, and get 25 lookup units each month. A food search uses one unit. After connecting, try “Find a raw pear and show me the fields I’d use in a food log.”

Every paid RAMROK Nutrition Cloud plan includes the full hosted food catalog for use in your commercial app. Your customers see your app’s name and logo when they search for a food, scan a barcode, or log a meal. [Catalog licensing](https://nutrition.ramrok.com/licensing#white-label)

The seven skills cover food search, barcode lookup, nutrition facts, portions, comparisons, recipes and reviewed corrections. Sign in through the RAMROK authorization window, choose a project and approve the permissions shown. Keep verification codes and credentials in that window. Use get_catalog_capabilities to see the current edition, allowed tools and usage. The RAMROK catalog returns food IDs, nutrition units, serving bases and catalog editions. A missing nutrient is null and a reported zero is 0.

To scale a match, pass the exact foodId from Search Foods or Barcode Lookup to Calculate Portions. Use a supported catalog serving for a kitchen measure, or weigh it in grams. Recipe Nutrition identifies each ingredient before combining amounts. [Combine tools](https://nutrition.ramrok.com/docs#combine-tools)

[Developer documentation](https://nutrition.ramrok.com/docs)

Projects can propose corrections when their connection exposes the proposal tool and has explicit foods:submit permission. The standard directory connection requests read and recipe scopes. A reviewer evaluates each proposal. [Plugin source](https://github.com/W89Labs/ramrok-nutrition-claude) · [Privacy](https://nutrition.ramrok.com/privacy) · [Support](https://nutrition.ramrok.com/support)
