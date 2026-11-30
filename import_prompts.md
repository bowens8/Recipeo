# RecipeMe import prompts

Copy one of these into a new message to Claude (claude.ai or the app), replace
`[URL]` (and `[INGREDIENT NAME]` where relevant), and send it. Claude will fetch
the page and reply with text in the exact format RecipeMe's importer expects —
copy that straight into the "Import from text" / "Import detailed data" modal.

Prompt #1 now researches full nutrition, pricing, and grocery-aisle data for every
ingredient in the recipe too, not just the recipe itself — paste the whole reply into
the recipe importer and any new ingredient it needs to create comes in fully filled out
automatically, not blank. Prompt #2 is still there for when you just want to
add/update one ingredient's data on its own, outside the context of any recipe.

---

## 1. Recipe → text file

```
Fetch this recipe page and convert it into this EXACT plain-text format for a
recipe importer. Output ONLY the formatted text — no commentary before or after,
no markdown code fences.

Format rules:
- Section headers (TITLE, SERVINGS, CUISINE, TAGS, INGREDIENTS, PANTRY ITEMS, INSTRUCTIONS) each go
  on their own independent line, in that order, spelled exactly as shown here — no
  colon, no punctuation, nothing else on that line. The content for that section
  starts on the line(s) immediately below the header, never on the same line as it.
  For example:
    TITLE
    Buffalo-Spiced Crispy Chicken Cutlets
    SERVINGS
    2
  NOT "TITLE: Buffalo-Spiced..." or "TITLE:" with the name on the same line.
- PANTRY ITEMS is for basic staples (salt, pepper, oil, butter, etc.) — split
  them out from INGREDIENTS if the source distinguishes "pantry staples" from
  the shopping list; otherwise just put everything under INGREDIENTS and omit
  the PANTRY ITEMS section entirely.
- Every ingredient line starts with "- " followed by a quantity, a unit, then
  the name — e.g. "- 8 oz broccoli florets" or "- 1/4 cup panko breadcrumbs".
  Fractions and decimals are both fine. If something has no natural unit, just
  give a count, e.g. "- 2 scallions". If a source ingredient has no amount at
  all (e.g. "salt, to taste"), just write the name with no number, e.g. "- Salt".
- Strip the name down to just the ingredient itself — no preparation, state, or
  usage notes attached. Cut off anything like: chopped/diced/minced/sliced/grated/
  shredded/crushed/cubed, cooled/room temperature/softened/melted/chilled/thawed,
  "cut into ___ pieces"/halved/quartered, divided, "to taste"/"for garnish"/"for
  serving"/"as needed", optional, or brand call-outs. Capitalize the result like a
  normal name. For example: "black coffee, cooled" → "Black Coffee". "onion, finely
  chopped" → "Onion". "unsalted butter, softened" → "Unsalted Butter". "2 boneless
  skinless chicken breasts, cut into 1-inch cubes" → keep the "2" and unit as given,
  but the name becomes "Chicken Breast". Only the qty/unit stay as given — clean
  the name part specifically. This matters: a name like "black coffee, cooled"
  won't match anything in an ingredient library or get useful nutrition/pricing
  data, but "Black Coffee" will.
- Use American units: tsp, tbsp, cup, fl oz, oz, lb — even if the source recipe
  gives amounts in metric (grams, kilograms, milliliters, liters), convert them
  (e.g. a source giving "200 g flour" should become roughly "1 1/2 cups flour" or
  "7 oz flour", whichever reads more naturally for that ingredient — flour/sugar/
  produce-by-weight usually read better in cups or oz, liquids in cups/fl oz,
  small amounts like spices in tsp/tbsp). Only fall back to g/kg/ml/l if there's
  truly no sensible American equivalent.
- INSTRUCTIONS are numbered "1.", "2.", etc., one step per line, in the source's
  original wording (condense only if a step is unreasonably long).
- SERVINGS is a single number. If the source gives a range (e.g. "4-6"), pick
  the lower number.
- CUISINE is one or two words naming the cuisine or category (e.g. "Mexican",
  "Italian", "Asian", "American", "Breakfast", "Dessert"). TAGS is one line of
  3-5 short lowercase tags separated by commas (e.g. "quick, one-pan, high-protein").
  Both go right after SERVINGS.

After the INSTRUCTIONS section, research and append a full data block for EVERY
distinct ingredient used above (skip only truly bare pantry staples like plain salt,
pepper, or water) — this lets the importer create each one with real nutrition,
pricing, and grocery-aisle data instead of a blank placeholder. Leave one blank line
before each block. Use this exact format per ingredient (same header rule as above —
each header word is its own bare line, no colon):

INGREDIENT
name: [the cleaned ingredient name — must exactly match what you wrote in the ingredient list above, not the raw recipe wording]
grocery_aisle: [one of: Produce, Meat & Seafood, Dairy & Eggs, Bakery, Frozen, Pantry & Dry Goods, Canned Goods, Condiments & Sauces, Spices & Seasonings, Beverages, Other]
UNIT_INFORMATION
standard_unit: [a natural AMERICAN serving/measure unit, e.g. cup_cooked, slice, tbsp, whole item — never a metric-style serving like "100g"]
standard_unit_weight_g: [grams that one standard_unit weighs]
calories_per_standard_unit: [calories in one standard_unit]
DENSITY_CONVERSION
[REQUIRED for every ingredient — never omit this section. Always include
 "grams_per_cup: [grams in one US cup, as the ingredient is normally measured —
 chopped, ground, shredded, or loose; give your best estimate for solids, spices,
 meats and produce too]". If the ingredient is also measured in distinct states, you
 may add lines like "grams_per_cup_dry: 185" or "grams_per_cup_cooked: 158" as well.
 ALSO include "grams_per_each: [grams one whole item weighs]" for anything that is
 counted or that recipes might list as a count — produce, eggs, dried chiles,
 cinnamon sticks, bay leaves, sausage links, chicken breasts/thighs, tortillas, etc.
 (e.g. a medium onion is "grams_per_each: 150").]
PACKAGE_INFORMATION
common_package_unit: [e.g. bag, box, jar, dozen]
units_per_package: [usually 1, unless a package = e.g. "12" if sold by the dozen]
package_weight_g: [total grams in one typical package]
PRICE_INFORMATION
ALDI
package_price: [your best current estimate in USD]
package_size_g: [grams in the package this price is for]
KROGER
package_price: [...]
package_size_g: [...]
GIANT_EAGLE
package_price: [...]
package_size_g: [...]

If you can't find a real price at one of the three stores, give your best estimate
based on similar products — don't skip the store, just estimate.

Recipe URL: [URL]
```

---

## 2. Ingredient (nutrition + store pricing) → text file

Grocery pages rarely have everything in one place, so this one asks Claude to
combine a product page with a general web search for nutrition data. Prices
will be Claude's best current estimate, not a live lookup — always worth a
sanity check before you rely on them for a big shopping trip.

```
I need data on one grocery ingredient formatted as an exact text block for an
importer. Research it (web search + fetch the URL if I gave you one) and output
ONLY the formatted text below — no commentary, no markdown code fences.

Format rules:
Every header line — INGREDIENT, UNIT_INFORMATION, DENSITY_CONVERSION,
PACKAGE_INFORMATION, PRICE_INFORMATION, and each store name (ALDI, KROGER,
GIANT_EAGLE) — is its own independent line with NOTHING else on it: no colon,
no value, no punctuation. The data that belongs to a header always starts on
the line(s) immediately below it, never on the same line as the header itself.
Only the "key: value" lines (name, standard_unit, package_price, etc.) use a
colon — headers never do. Example of correct layout:
  INGREDIENT
  name: Jasmine Rice
  UNIT_INFORMATION
  standard_unit: cup_cooked
NOT "INGREDIENT: Jasmine Rice" or "UNIT_INFORMATION: standard_unit: ...".

INGREDIENT
name: [the ingredient's common name]
grocery_aisle: [one of: Produce, Meat & Seafood, Dairy & Eggs, Bakery, Frozen, Pantry & Dry Goods, Canned Goods, Condiments & Sauces, Spices & Seasonings, Beverages, Other]
UNIT_INFORMATION
standard_unit: [a natural AMERICAN serving/measure unit, e.g. cup_cooked, slice, tbsp, whole item — never a metric-style serving like "100g"]
standard_unit_weight_g: [grams that one standard_unit weighs]
calories_per_standard_unit: [calories in one standard_unit]
DENSITY_CONVERSION
[REQUIRED for every ingredient — never omit this section. Always include
 "grams_per_cup: [grams in one US cup, as the ingredient is normally measured —
 chopped, ground, shredded, or loose; give your best estimate for solids, spices,
 meats and produce too]". You may also add lines like "grams_per_cup_dry: 185" or
 "grams_per_tbsp: 14" if useful.
 If this ingredient is naturally counted as whole items (an onion, an egg, a bell
 pepper, a dried chile, a sausage link) but recipes might also call for it by weight
 or volume, ALSO include "grams_per_each: [grams one whole item weighs]" — e.g. for
 a medium onion, "grams_per_each: 150".]
PACKAGE_INFORMATION
common_package_unit: [e.g. bag, box, jar, dozen]
units_per_package: [usually 1, unless a package = e.g. "12" if sold by the dozen]
package_weight_g: [total grams in one typical package]
PRICE_INFORMATION
ALDI
package_price: [your best current estimate in USD]
package_size_g: [grams in the package this price is for]
KROGER
package_price: [...]
package_size_g: [...]
GIANT_EAGLE
package_price: [...]
package_size_g: [...]

If you can't find a real price at one of the three stores, give your best
estimate based on similar products and say so in a line right after this block
(clearly separate from the formatted text above, since that part needs to be
pasted in as-is).

Ingredient: [INGREDIENT NAME]
Optional product page URL: [URL or leave blank]
```
