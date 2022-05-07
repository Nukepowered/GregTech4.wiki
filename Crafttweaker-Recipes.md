# CraftTweaker Support

From version 4.16.40 we implemented CraftTweaker support (MineTweaker3)
## Machine Recipes

For now CT integration supports full recipes change, to use it you need to get familiar with GT recipe sst
#### CraftTweaker classes

| Name          | Package                               | Description                                                                              |
|---------------|---------------------------------------|------------------------------------------------------------------------------------------|
| RecipeMaps    | mods.gregtechmod.recipe.RecipeMaps    | Contains all GT recipe maps                                                              |
| RecipeMap     | mods.gregtechmod.recipe.RecipeMap     | Unified Object that contains all recipes and logic for searching of them                 |
| Recipe        | mods.gregtechmod.recipe.Recipe        | Unified Object represent a machine recipe. All inputs, outputs, chances, energy and time |
| RecipeFactory | mods.gregtechmod.recipe.RecipeFactory | Helps to create new Recipe instance and register it                                      |
| Ingredient    | mods.gregtechmod.recipe.Ingredient    | Represents ingredient of recipe inputs (contains count and item variatns that suits)     |
| ChancedOutput | mods.gregtechmod.recipe.ChancedOutput | Represents output that is result of chance                                               |