# CraftTweaker Support

From version 4.16.40 we implemented CraftTweaker support (MineTweaker3)
## Machine Recipes

For now CT integration supports full recipes change, to use it you need to get familiar with GT recipe sst
### CraftTweaker classes

| Name          | Package                               | Description                                                                              |
|---------------|---------------------------------------|------------------------------------------------------------------------------------------|
| RecipeMaps    | mods.gregtechmod.recipe.RecipeMaps    | Contains all GT recipe maps                                                              |
| RecipeMap     | mods.gregtechmod.recipe.RecipeMap     | Unified Object that contains all recipes and logic for searching of them                 |
| Recipe        | mods.gregtechmod.recipe.Recipe        | Unified Object represent a machine recipe. All inputs, outputs, chances, energy and time |
| RecipeFactory | mods.gregtechmod.recipe.RecipeFactory | Helps to create new Recipe instance and register it                                      |
| Ingredient    | mods.gregtechmod.recipe.Ingredient    | Represents ingredient of recipe inputs (contains count and item variatns that suits)     |
| ChancedOutput | mods.gregtechmod.recipe.ChancedOutput | Represents output that is result of chance                                               |

### Classes documentation
Full documentation of CT classes

#### RecipeMaps
| Type | Returns | Description |
|---|----|----|
| getRecipeMap(mapName: String) | RecipeMap | Will provide you with specified RecipeMap instance |

##### Available Recipe Maps

Information about inputs/outputs limit can bee seen in code [here] in order of (minInputs, maxInputs, minOutputs, maxOutputs, minFluidInputs, maxFluidInputs, minFluidOutputs, maxFluidOutputs) (https://github.com/Nukepowered/GregTech4/blob/master/src/main/java/gregtechmod/common/recipe/RecipeMaps.java)

| Name |
|------|
| FUSION_REACTOR |
| CENTRIFUGE |
| ELECTROLYZER |
| GRINDER |
| BLAST_FURNACE |
| BRONZE_BLAST_FURNACE |
| IMPLOSION_COMPRESSOR |
| SAWMILL |
| VACUUM_FREEZER |
| CHEMICAL |
| DISTILLATION |
| WIREMILL |
| BENDING |
| ALLOY_SMELTING |
| ASSEMBLING |
| CANNING |
| LATHE |
| CUTTING |
| EXTRUDING |
| HAMMER |
| PRINTER |
| PULVERIZING |
| DIESEL_FUELS |
| TURBINE_FUELS |
| HOT_FUELS |
| DENSE_FUELS |
| PLASMA_FUELS |
| MAGIC_FUELS |
| STEAM_FUELS |

##### Example of usage
```zs
val BENDING = RecipeMaps.getRecipeMap("BENDING");
```