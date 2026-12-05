---
type: project-support
project: "[[(complexity calc) design recipe complexity scoring system]]"
---

# Component Scoring Framework
## 1. Washing & Prep Work
### Washing Produce
- **Quick rinse only** (produce goes straight from wash → chop): No separate count, absorbed into the chopping step
- **Additional effort required** (salad spinner, patting dry, scrubbing, de-gritting leeks, storing herbs in water): Washing (+1) + Chopping (+1) = 2 components
### Soaking
- Each item that requires soaking (+1 per item) - e.g., dried beans, dried chiles
## 2. Cutting & Chopping
### Chopping Individual Produce
- Each type of produce that requires chopping, slicing, dicing, mincing, or other knife work (+1 per item)
- Juicing citrus (+1) - this counts as cutting/prep work on produce
### Chopping/Shredding Cooked Meat
- Chopping or shredding already-cooked meat (+1)
### Cutting/Trimming Raw Meat
- **Portioning/Trimming raw meat** (+1) - e.g., breaking down chicken, cubing stew meat,  removing fat, silverskin
### Grinding Spices
- Grinding whole spices (+1 per type that needs grinding)
## 3. Sauce Making & Seasoning Prep
### Making a Sauce
Each of these categories counts as a single prep step, no matter the number of items within each category. However, any additional prep (such as chopping produce or grinding spices) counts as its own component on top of the grouped categories:
- **Spices** (+1 for all spices used in the sauce, grouped together)
- **Condiments** - sauces/vinegars/oils from bottle (+1 for all bottled liquids, grouped together)
- **Pre-prepped produce** (+1 for all items that have already been prepped - either store-bought jarred/canned items that need additional prep like chopping jarred roasted peppers, OR items you prepped earlier)
    - Note: If the pre-prepped item needs chopping, that counts separately under "Chopping Individual Produce"
### Prepping for Cooking
Follow the sauce component grouping rules above:
- **Seasoning meat** - spices (+1), oils/condiments (+1)
- **Seasoning veggies for roasting** - spices (+1), oils (+1)
- **Prepping for Sous Vide** - each bag is summed separately using sauce component rules
## 4. Cooking & Transformation
### Cooking/Roasting/Sautéing/Sous Vide
- **Each pan/pot/cooking vessel needed** (+1)
    - Pans where components are added successively into the same pan can be considered as one pan
    - One caveat: if food is cooked in the same pan but needs to be removed before adding other ingredients (additional +1)
- **Blending** (+1) - using a blender counts as using cooking equipment
- **Each distinct cooking step** (+1) - e.g., toasting chiles, roasting vegetables, simmering beans
### For Doughs
- **Making + kneading/stirring** (+1)
- **Set to rise** (+1)
- **Shaping** (+1)
- **Cooking** - see Cooking/Roasting/Sautéing section above
### Heating Tortillas/Breads
- Heating tortillas or breads (+1)
## 5. Finishing & Garnishing
Individual prep steps for finishing ingredients count separately (e.g., chopping fresh herbs, toasting nuts, zesting citrus). Then group the actual application by category:
- **Finishing spices/seasonings** (+1 grouped) - flaky salt, black pepper, Tajín, etc.
- **Finishing condiments/drizzles** (+1 grouped) - honey, olive oil, balsamic, hot sauce, etc.
- **Finishing herbs** (if pre-prepped/dried) (+1) - dried parsley, store-bought microgreens used as-is
- **Pre-prepped toppings** (+1 grouped) - store-bought items used as-is like pico de gallo, pickled onions, etc.
## 6. Assembly
- **Complex assembly only** (+1) - layering components, constructing dishes with multiple elements, composed plating
- **Simple assembly** (tossing salad, mixing ingredients together, dumping into a bowl) - No additional count

---
## Two-Tier Component System?
What if we track components at two levels:
### **1. Base Recipe Complexity (as written)**
This is what we've been calculating - the components required if you follow the recipe exactly as specified.

### **2. Full Complexity (with all dependencies)**
This includes the prep work for any "assumed prepped" ingredients:
- Cooked chicken → add portioning (+1), cooking (+1)
- Pico de gallo → add all chopping steps + mixing
- Pickled red onions → add slicing onion (+1), making brine (+1), waiting time
- Lime juice → already counted in the base recipe

---
## Recipe Metadata Tags
Each ingredient could have a **prep assumption tag**:
- `store_bought_ok` - pico de gallo, pickled onions (can buy jarred)
- `batch_prep` - cooked chicken, caramelized onions (make in advance, store)
- `day_of` - fresh lime juice, chopped cilantro (must be fresh)

Then you could calculate:
- **Minimum complexity** = base recipe + only `day_of` components
- **Maximum complexity** = base recipe + all dependencies from scratch
- **Typical complexity** = base recipe + some subset based on your usual workflow

