---
type: effort-support
effort: "[[Build Agentic Meal Planning System]]"
---

Agentic AI idea
- Weekly meal planning
- Recipe database/viewer? Alternative to paprika that would allow more integration with AI for recipe database maintenance
	- Support ability to suggest recipes from previous meals (based on schedule for the week)
		- Tags:
			- Number of components/prep time: high, medium, low
			- Cook time/activity level: high, medium, low X active, passive
			- Macros match: high, medium, low
			- Hobby food: yes, no 
			- Group meal: yes, no
			- Freezer friendly: yes, no
	- View of weekly prep schedule
	- View of meals for the week
	- Recipe execution view
	- Grocery list view
	- Recipe importer specific to my database (tags, format, etc.)
	- Graph based set-up such that components can be reused and combined into recipes and/or meals/menus (requires intelligent decomposition - see below)
- Macro calculator + recipe adjuster

Workflow steps brainstorm
* Brainstorm meal concept
	* Categories: 
		* macro friendly
			* High protein, high fiber, low fat, low calorie (maybe target ratios of each macro to calories or at least have this info for each recipe)
		* easy
			* Minimal prep (chopping produce, making sauces)
			* Want this for meals where I don't have a prep session (either weekend or work from home day with time)
		* easy to prep ahead
			* Can be more elaborate meal but with minimal work day of to prepare - looking for warming up and/or assembling (different from chopping)
			* Good for working in person days but have option for prep session earlier in the week
		* technique focused
			* Trying something new
			* These would be when I ahve more time and am considering cooking a hobby or these meals
		* good for a crowd
		* long cook time
			* Best for work from home days 
		* large freezer batch
			* Pay attention to freezer texture
	- Food style preferences
* Generate recipe
	* Include all prep ahead steps including how long they will last before meal
		* Prep ahead should include
			* washing + chopping of produce
			* wash and prep herbs
			* make sauces
			* sous vide/cook meat?
			* make broth
	* Include detailed information on technique with explanations
	* Quantities
		* Scale based on common quantities
			* 1lb increments of ground meat
			* Components of whole chicken (i.e. 2 chicken breast)
			* Can of beans
		* Make the recipe *normal* first
		* Make reasonable additions/subtractions/swaps to fit macros
* Create paprika recipe files
	* Include mise en pace?
* Create weekly prep schedule
* Create weekly meal schedule
	* Work from office/home schedule
	* Any group meals
	* Meal prep time availability
* Create weekly shopping list
* Calculate recipe macros
* Consider common macro friendly swaps/techniques
	* Add volume using veggies
		* mushrooms to ground meat
	* Use low/no fat greek yogurt or cottage cheese for creamy elements
	* Consider farro, barley, brown rice or other high fiber grains in place of white rice
	* Mix roasted cauliflower and/or beans with grain base
	* Low carb tortillas
* Add prep schedule direction to Things3


---

What does the week look like (determine what types of meals we are looking for)
- Work from office
	- Want a pre-prepped or easy meal (depending ton meal prep availability)
		- Want food on the table with 30-45 minutes (should encompass prep, cook, and assembly time)
	- Potential for set and forget long cooks (sous vide, crockpot)
- Work from home
	- Opens option to do a babysitting long cook (sous vide, crockpot, simmer, oven braise, etc.) 
	- Potential for prep session (depending on work load) or longer assembly/warm-up
		- Either for that night for prep a few things for the upcoming week
		- Prep sessions could be morning/lunch/afternoon
			- morning and Lunch sessions need to be quick (<15 minutes) - more prep focused
			- Afternoon could be an hour - can be prep or assembly
- Any group meals
	- Things easily made in large quantities
	- Need to ask whether we are going fussy or simple
	- Two categories of food here
		- More complex/interseting
		- Standard crowd pleasers
			- pizza
			- pasta
			- sandwiches
			- breakfast for dinner
			- tacos
			- etc.
	- Generally less worried about macros for these than standard meals (but check if I don't care at all or only care a mediums amount)
- Meal prep time availability
	- Allows for more elaborate/tasty meals throughout the week
	- Need to adjust complexity of meals for the week if there isn't prep time
	- There are different levels of prep:
		- Full sunday prep day (do it all at once - can do more here)
		- Smaller chunks like after work on WFH days (see WFH section)
- Any days don't need meals?
	- Helpful to determine the number of meals to plan for week


Component determining meal complexity (easy vs. involved) 
- Prep time
	- Chopping + sauces/dressings
	- Number of components
- Cook time
	- Length of cook time
	- Set and forget or active cook time

Counting components/prep
- Chopping individual produce (+1)
- Chopping/shredding cooked meat (+1)
- Cutting/trimming raw meat (+1)
- Grinding spices (+1)
- Making a sauce (each of these bullet points would be considered a single prep step, no matter the number of each (i.e. all spices count as one component), however, any prep such as chopping produce or grinding spices each count as their own component on top of the grouped categories)
	- spices (+1)
	- sauces/vinegers/oils from bottle (+1)
	- pre-prepped produce (+1)
- Prepping for cooking (follow sauce component rules)
	- Seasoning meat 
	- Seasoning veggies for roasting
	- Prepping for Sous vide (each bag summed separately using sauce component rules)
	- Rinsing rice (+1)
- Cooking/roasting/Sautéing/Sous Vide
	- Each pan needed (+1)
		- Pans where components are added successively into the same pan, can be considered as one pan
		- One caveat - if food is cooked in the same pan but needs to be removed before adding other ingredients (additional +1)
- Washing produce (+1) per component (prepping herbs is also included in washing)
- Using prepped herbs during assembly (+1)
- For doughs
	- Making + kneeding/stiring (+1)
	- Set to rise (+1)
	- Shaping (+1)
	- Cooking (see cooking/roasting/sautéing/sous vide section)
- Heating tortillas/breads (+1)


---
1. (?) Ingredients 
	- hold macro information
	- Want to track list of swaps - i.e. yogurt vs. sour cream
	- (?) prep steps - i.e. washing produce (mostly herbs tbh)
2. Component 
	- Want to track list of swaps - i.e. poached chicken, sous vide chicken, rotisserie chicken
	- Component score
	- Active/passive time
	- Prep ahead capacity/storage time
3. Recipe (made up of Components + ingredients) - someone would eat it without added anything beyond what is in the recipe (pico de gallo would be a component -> pico de gallo + chips would be a recipe)
	- Component score
	- Active/passive time
	- (?) Prep ahead capacity/storage time
	- Macro ratios
4. Meal/Menu (made up of Components + Recipes) - mezze platter; Shredded beef sandwhiches + slaw
	- Component score
	- Active/passive time


Work Pattern Framework:
Sequence of phrases
- active
- passive(minutes, attended/unattended)


Agent List
- Breaking down recipes into components
- Determine meal criteria from weekly info (+ select appropriate meals from database)
- Generate new meal *concepts* based on my taste preferences and loose macros
- Determine macros of ingredient (might be able to script this to save money)
- Calculate component scores of recipe
- Macro friendly swap/portion expert
- Expert on what a *good* meal is (reasonable ratios of ingredients)
- Planner - placing prep tasks on days based on schedule



When given a recipe and a grocery list:
1. Look through the database to see if the ingredient IN ITS LISTED FORM is present in the database
	* If yes, add the entity (either Ingredient or RecipeEntity) to the list of ingredients
	* If not, proceed to the next step
2. Determine if the ingredient IN ITS CURRENT FORM is present in the grocery list
	- If yes, create an Ingredient objects for that ingredient
	- If not, proceed to the next step
3. Present the user with the list of ingredients that were not processed in steps 1 & 2