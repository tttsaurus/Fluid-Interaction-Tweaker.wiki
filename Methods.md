Firstly

`import mods.fluidintetweaker.FITweaker;`

# For v1.3.x

## Available Methods

### `List<String> addRecipe()`

The returned value `List<String>`, which turns to a zs array in scripts, contains the recipe keys you just added.

* `addRecipe(ILiquidStack liquidInitiator, boolean isSourceA, ILiquidStack liquidSurrounding, boolean isSourceB, IBlock outputBlock, @Optional String extraInfoLocalizationKey);`
* `addRecipe(ILiquidStack liquidInitiator, boolean isSourceA, ILiquidStack liquidSurrounding, IBlock outputBlock, @Optional String extraInfoLocalizationKey)`
* `addRecipe(ILiquidStack liquidInitiator, ILiquidStack liquidSurrounding, IBlock outputBlock, @Optional String extraInfoLocalizationKey)`

* `addRecipe(ILiquidStack liquidInitiator, boolean isSourceA, IBlock blockSurrounding, IBlock outputBlock, @Optional String extraInfoLocalizationKey)`
* `addRecipe(ILiquidStack liquidInitiator, IBlock blockSurrounding, IBlock outputBlock, @Optional String extraInfoLocalizationKey)`

**For parameters**

* `isSourceA` determines whether `liquidInitiator` is a fluid source.
* `isSourceB` determines whether `liquidSurrounding` is a fluid source.
* `sth. Initiator` means that it always turns to an `outputBlock` when interacting, except the fluid above & fluid below case. To be more specific, in a fluid above & fluid below case, it's always that fluid below turns to a block.
* `sth. Surrounding` doesn't turn to an `outputBlock` when interacting, except the fluid above & fluid below case.
* if `isSource sth.` parameter is ignored in the function, that means it's automatically set to true & false.
* `extraInfoLocalizationKey` determines the extra info displayed in the jei recipe.

### `void removeAllRecipes()`

It doesn't remove the vanilla lava & water interaction.

* `removeAllRecipes()`

