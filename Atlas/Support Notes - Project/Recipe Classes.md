---
type: project-support
project: "[[(recipe database) design modular recipe and ingredient database]]"
---
Abbv version for quick view
```python
class Ingredient:
    name: str
    # swaps: List[Ingredient, RecipeEntity]  # other ingredients you could buy instead
    # shelf_life_days: int  # how long after purchase
    
class RecipeEntity:
    name: str
    # entity_type: Enum["component", "recipe", "meal"]
    # component_score: float
    # ingredients: List[Tuple[RecipeEntity, Quantity]]
    # time_sequence: List[TimeStep]
    # min_prep_ahead: int
    # max_prep_ahead: int
    # freezes_well: bool
    # swaps: List[RecipeEntity, Ingredient]
    # instructions: str

class TimeStep:
    # type: Enum["active", "passive"]
    # duration: int | None
    # attention: Enum["attended", "unattended"] | None
    # description: str

class Quantity:
    # amount: float
    # unit: str
```

Full classes
```python
class Ingredient:
    """
    Items purchased from a store in their as-sold form.
    Leaf nodes - cannot contain other entities.
    """
    name: str
    
    macros: MacroProfile
    """base USDA data"""
    
    swaps: List[Ingredient, RecipeEntity]  # other ingredients you could buy instead
	"""
    Alternative entities that can substitute for this one.
    Can cross hierarchy levels.
    Examples:
    - Ingredient level: greek yogurt ↔ sour cream
    - Component level: poached chicken ↔ rotisserie chicken
    """
    
    shelf_life_days: int  # how long after purchase
    """shelf life from purchase"""
    
class RecipeEntity:
    """
    Universal entity representing any level of the recipe hierarchy.
    Can be an ingredient, component, recipe, or meal.
    Forms a tree structure where entities reference child entities.
    """
    
    # Core Identity
    # -------------
    name: str
    """Human-readable name of this entity (e.g., 'Greek Yogurt', 'Pickled Red Onions', 'Stuffed Peppers')"""
    
    entity_type: Enum["component", "recipe", "meal"]
    """Optional tag for filtering/display. Not structurally enforced - purely for UX."""
    
    # Composition
    # -----------
    ingredients: List[Tuple[RecipeEntity, Quantity]]
    """
    Child entities that make up this entity.
    Quantity includes amount and unit (e.g., (chicken_breast_entity, (200, 'g'))).
    """
    
    # Nutrition
    # ---------
    macros: MacroProfile
    """
    Nutritional information for this entity.
	sum of child entity macros
    Details of MacroProfile TBD.
    """
    
    # Timing
    # ------
    time_sequence: List[TimeStep]
    """
    Ordered sequence of work phases.
    Each TimeStep captures active work or passive waiting.
    """
    
    min_prep_ahead: int
    """
    Minimum time (in minutes) this must be prepared before use.
    - 0 = can be used immediately after making
    - 720 = must be made 12 hours in advance (e.g., pickled onions)
    """
    
    # Reusability
    # -----------
    component_score: float
    """
    Measure of preparation complexity and reusability.
    - Higher values indicate more complex preparation
    - Used to assess batch cooking value
    Calculation method defined in previous chat.
    """
    
    # Storage
    # -------
    max_prep_ahead: int
    """
    How long this can be stored after preparation (in days).
    - For components/recipes: refrigerated storage duration
    - Examples: fresh basil = 5, pickled onions = 14, dry beans = 730
    """
    
    freezes_well: bool
    """
    Whether this entity maintains quality when frozen.
    For composite entities: if False, check children recursively for freezable components.
    """
    
    freeze_storage_days: int
    """
    How long this can be stored frozen (in days).
    0 if freezes_well = False.
    """
    
    thaw_method: str | None
    """
    Instructions for thawing if freezes_well = True.
    Examples: 'overnight in fridge', 'microwave defrost', 'cook from frozen'
    None if doesn't freeze.
    """
    
    # Substitutions
    # -------------
    swaps: List[RecipeEntity, Ingredient]
    """
    Alternative entities that can substitute for this one.
    Can cross hierarchy levels.
    Examples:
    - Ingredient level: greek yogurt ↔ sour cream
    - Component level: poached chicken ↔ rotisserie chicken
    - Recipe level: typically empty
    """
    
    # Instructions
    # ------------
    instructions: str
    """
    Preparation instructions for this entity.
    For components: detailed cooking method.
    For recipes: assembly instructions (assumes components are already prepared).
    """


class TimeStep:
    """
    Represents a single phase in the cooking timeline.
    """
    
    type: Enum["active", "passive"]
    """
    - active: Hands-on work (no duration tracked - component_score captures complexity)
    - passive: Waiting period with specified duration
    """
    
    duration: int | None
    """
    Duration in minutes.
    - None for active steps (duration not tracked)
    - Integer for passive steps (e.g., 720 for 12-hour pickle)
    """
    
    attention: Enum["attended", "unattended"] | None
    """
    Required attention level during passive steps.
    Only applicable when type = "passive".
    - attended: Must stay nearby (e.g., "stir every 5 minutes")
    - unattended: Can leave house/sleep (e.g., "overnight in fridge")
    - None for active steps
    """
    
    description: str
    """
    Human-readable description of this step.
    Examples: "slice onions and make brine", "simmer covered", "refrigerate to pickle"
    """


class Quantity:
    """
    Represents an amount of an ingredient/component.
    """
    
    amount: float
    """Numeric quantity (e.g., 200, 2.5)"""
    
    unit: str
    """
    Unit of measurement.
    Examples: 'g', 'kg', 'ml', 'l', 'cup', 'tbsp', 'tsp', 'whole', 'oz', 'lb'
    """
```



