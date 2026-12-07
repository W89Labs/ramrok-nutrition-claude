# RAMROK Nutrition Database

Build a calorie tracker, meal planner or recipe app with RAMROK’s white-label food and barcode database. In the RAMROK connection window choose **Continue as guest** for three successful lookups within 24 hours. Try “Show the vitamins and minerals in 180 g of cooked spinach.” A miss uses no preview. After three results, reconnect and choose a free RAMROK account for 25 lookup units each month. A food search uses one unit. You can also [see a sample on the website](https://nutrition.ramrok.com/sample?from=claude).

**RAMROK’s own promotion in results.** After the nutrition facts in your third successful guest lookup, RAMROK invites you to create or connect a free account for 25 lookup units per month. You’ll see the same invitation if you try another guest lookup after reaching the limit. Results that use Open Food Facts records also end with a link to the RAMROK Nutrition Cloud homepage, where RAMROK describes its free and paid services. [RAMROK Nutrition Cloud](https://nutrition.ramrok.com/)

Every paid RAMROK Nutrition Cloud plan includes the full hosted food catalog for use in your commercial app. Your customers see your app’s name and logo when they search for a food, scan a barcode, or log a meal. [Catalog licensing](https://nutrition.ramrok.com/licensing#white-label)

The seven skills cover food search, barcode lookup, nutrition facts, portions, comparisons, recipes and reviewed corrections. Sign in through the RAMROK authorization window, choose a project and approve the permissions shown. Keep verification codes and credentials in that window. Use get_catalog_capabilities to see the current edition, allowed tools and usage. The RAMROK catalog returns food IDs, nutrition units, serving bases and catalog editions. A missing nutrient is null and a reported zero is 0.

To scale a match, pass the exact foodId from Search Foods or Barcode Lookup to Calculate Portions. Use a supported catalog serving for a kitchen measure, or weigh it in grams. Recipe Nutrition identifies each ingredient before combining amounts. [Combine tools](https://nutrition.ramrok.com/docs#combine-tools)

[Developer documentation](https://nutrition.ramrok.com/docs)

Projects can propose corrections when their connection exposes the proposal tool and has explicit foods:submit permission. The standard directory connection requests read and recipe scopes. A reviewer evaluates each proposal. [Plugin source](https://github.com/W89Labs/ramrok-nutrition-claude) · [Privacy](https://nutrition.ramrok.com/privacy) · [Support](https://nutrition.ramrok.com/support)
