Related packages:
- `mods.fluidintetweaker.FITweaker`
- `mods.fluidintetweaker.FBTweaker`

# For v1.5.x

The API stabilizes and there are only some minor changes and additions compared to **v1.4.x**.

## Changes

- All occurrence of the method arguments, `ComplexOutput` (both `ComplexOutput` from `interaction` & `behavior`), `InteractionEvent`, and `BehaviorEvent`, are replaced with the zen classes, `ComplexOutputBuilder` specifically `mods.fluidintetweaker.interaction.ComplexOutputBuilder` & `mods.fluidintetweaker.behavior.ComplexOutputBuilder`, `InteractionEventBuilder`, and `BehaviorEventBuilder`.<br>Moreover, the method `done()` is removed.<br><br>As a result, simply<br>replace all `FITweaker.outputBuilder() ... .done()` with `FITweaker.outputBuilder() ...`<br>replace all `FITweaker.eventBuilder() ... .done()` with `FITweaker.eventBuilder() ...`

- `BehaviorEventBuilder.createEntityConversionEvent(String idFrom, String idTo)` is replaced with `BehaviorEventBuilder.createEntityConversionEvent(IEntityDefinition entityDefinitionFrom, IEntityDefinition entityDefinitionTo)`.<br><br>As a result, simply<br>replace all `FITweaker.eventBuilder().createEntityConversionEvent("modid1:name1", "modid2:name2")` with `FITweaker.eventBuilder().createEntityConversionEvent(<entity:modid1:name1>, <entity:modid2:name2>)`

- `BehaviorEventBuilder.addCondition(String className, Object[] params)` and `InteractionEventBuilder.addCondition(String className, Object[] params)` are replaced with `[Whatever Builder It Is].addCondition(Condition condition, Object[] params)`. You might want to know that `Condition` refers to `mods.fluidintetweaker.interaction.Condition` or `mods.fluidintetweaker.behavior.Condition`.<br><br>As a result, simply<br>replace all `.addCondition("whatever", [...])` with `.addCondition(Condition.whatever, [...])`

***

## Additions

- Added `InteractionEventBuilder.setSound(String sound)`
- Added `InteractionEventBuilder.setParticle(String particle)`
- Added `mods.fluidintetweaker.interaction.Condition.biome`; Constructor is `Biome(String biomeName)`
- Replaced `InteractionEventBuilder.createExplosionEvent(float strength, boolean damagesTerrain)` with `InteractionEventBuilder.createExplosionEvent(float strength, boolean damagesTerrain, boolean hasParticles)`

For v1.5.1

- Added `mods.fluidintetweaker.interaction.Condition.dimension`; Constructor is `Dimension(int dimID)`

***

## Example Script

```zenscript
import mods.fluidintetweaker.FITweaker;
import mods.fluidintetweaker.interaction.Condition;

FITweaker.addRecipe(<liquid:lava>, <liquid:cobalt>,
    FITweaker.outputBuilder().
        addEvent(FITweaker.eventBuilder().createSetBlockEvent(<blockstate:minecraft:diamond_block>)
            .setSound("block.chest.close")
            .setParticle("explode")
            .addCondition(Condition.biome, ["minecraft:beaches"])));

FITweaker.addRecipe(<blockstate:taiga:karmesine_ore>, <liquid:glass>, 
    FITweaker.outputBuilder()
        .addEvent(FITweaker.eventBuilder().createSpawnEntityItemEvent(<item:contenttweaker:karmesine_crystal_shard>, 1)
            .setParticle("explode"))
        .addEvent(FITweaker.eventBuilder().createSetBlockEvent(<item:minecraft:stone>.asBlock().definition.getStateFromMeta(5))
            .addCondition(Condition.byChance, [0.2f])));
```

***

# For v1.4.x

## Methods From `FITweaker`

### `List<String> addRecipe(...)`

The returned value, `List<String>`, contains the recipe keys you just added.

**Simple Block Output**

* `addRecipe(ILiquidStack liquidInitiator, boolean isSourceA, ILiquidStack liquidSurrounding, boolean isSourceB, IBlockState outputBlock, @Optional String extraInfoLocalizationKey)`
* `addRecipe(ILiquidStack liquidInitiator, boolean isSourceA, ILiquidStack liquidSurrounding, IBlockState outputBlock, @Optional String extraInfoLocalizationKey)`
* `addRecipe(ILiquidStack liquidInitiator, ILiquidStack liquidSurrounding, IBlockState outputBlock, @Optional String extraInfoLocalizationKey)`

* `addRecipe(ILiquidStack liquidInitiator, boolean isSourceA, IBlockState blockSurrounding, IBlockState outputBlock, @Optional String extraInfoLocalizationKey)`
* `addRecipe(ILiquidStack liquidInitiator, IBlockState blockSurrounding, IBlockState outputBlock, @Optional String extraInfoLocalizationKey)`
* `addRecipe(IBlockState blockInitiator, ILiquidStack liquidSurrounding, boolean isSourceB, IBlockState outputBlock, @Optional String extraInfoLocalizationKey)`
* `addRecipe(IBlockState blockInitiator, ILiquidStack liquidSurrounding, IBlockState outputBlock, @Optional String extraInfoLocalizationKey)`

**Complex Output**

* `addRecipe(ILiquidStack liquidInitiator, boolean isSourceA, ILiquidStack liquidSurrounding, boolean isSourceB, ComplexOutput output, @Optional String extraInfoLocalizationKey);`
* `addRecipe(ILiquidStack liquidInitiator, boolean isSourceA, ILiquidStack liquidSurrounding, ComplexOutput output, @Optional String extraInfoLocalizationKey)`
* `addRecipe(ILiquidStack liquidInitiator, ILiquidStack liquidSurrounding, ComplexOutput output, @Optional String extraInfoLocalizationKey)`

* `addRecipe(ILiquidStack liquidInitiator, boolean isSourceA, IBlockState blockSurrounding, ComplexOutput output, @Optional String extraInfoLocalizationKey)`
* `addRecipe(ILiquidStack liquidInitiator, IBlockState blockSurrounding, ComplexOutput output, @Optional String extraInfoLocalizationKey)`
* `addRecipe(IBlockState blockInitiator, ILiquidStack liquidSurrounding, boolean isSourceB, ComplexOutput output, @Optional String extraInfoLocalizationKey)`
* `addRecipe(IBlockState blockInitiator, ILiquidStack liquidSurrounding, ComplexOutput output, @Optional String extraInfoLocalizationKey)`

Specifically, `ComplexOutput` in this section refers to `com.tttsaurus.fluidintetweaker.common.api.interaction.ComplexOutput`.

**For parameters**

* `isSourceA` determines whether `liquidInitiator` is a fluid source.
* `isSourceB` determines whether `liquidSurrounding` is a fluid source.
* `sth. Initiator` means that it always turns into an `outputBlock` when interacting, except the fluid above & fluid below case. To be more specific, in a fluid above & fluid below case, it's always that fluid below turns into a block.
* `sth. Surrounding` doesn't turn into an `outputBlock` when interacting, except the fluid above & fluid below case.
* if `isSource sth.` parameter is ignored in the function, that means it's automatically set to true & false.
* `extraInfoLocalizationKey` determines the extra info displayed in the jei recipe.
* `output` which is an alternative to `outputBlock` supports complicated outputs with conditions.

***

### `ComplexOutputBuilder outputBuilder()`

It returns the builder for `ComplexOutput`. Here are some methods from `ComplexOutputBuilder`.
`ComplexOutput` is composed of several `InteractionEvent`s. Call `done()` when finished adding `InteractionEvent`s to get a `ComplexOutput`.

* `ComplexOutputBuilder addEvent(InteractionEvent event)`
* `ComplexOutput done()`

***

### `InteractionEventBuilder eventBuilder()`

It returns the builder for `InteractionEvent`. Here are some methods from `InteractionEventBuilder`. Call `done()` when finished adding conditions to get a `InteractionEvent`.

**Only call one of the `create...` methods to create**

* `InteractionEventBuilder createSetBlockEvent(IBlockState blockState)`
* `InteractionEventBuilder createExplosionEvent(float strength, boolean damagesTerrain)`
* `InteractionEventBuilder createSpawnEntityEvent(String id)`
* `InteractionEventBuilder createSpawnEntityItemEvent(IItemStack itemStack, int amount)`
* `InteractionEventBuilder createSetFluidEvent(ILiquidStack liquidStack)`
* `InteractionEventBuilder createSetFluidEvent(ILiquidStack liquidStack, boolean isSpreadingUpward)`
* `InteractionEventBuilder addCondition(String className, Object[] params)`
* `InteractionEvent done()`

**Available condition constructors**

* `ByChance(float probability)`
* `IsInitiatorAbove()`
* `FluidLevel(int fluidIndex, int level)` Notice: `fluidIndex` can only be `0` or `1` which refers to `initiator` or `surrounding`

***

### `void autoAddJEIRecipe(boolean flag)`

It's on by default but you can turn it off so your recipes will not be displayed on jei then.

***

### `void addJEIRecipeWrapper(...)`

You can use this function to add jei-only recipes.

* `addJEIRecipeWrapper(ILiquidStack liquidInitiator, int fluidStateA, ILiquidStack liquidSurrounding, int fluidStateB, ComplexOutput output, @Optional String extraInfoLocalizationKey)`
* `addJEIRecipeWrapper(ILiquidStack liquidInitiator, int fluidStateA, IBlockState blockSurrounding, ComplexOutput output, @Optional String extraInfoLocalizationKey)`
* `addJEIRecipeWrapper(IBlockState blockInitiator, ILiquidStack liquidSurrounding, int fluidStateB, ComplexOutput output, @Optional String extraInfoLocalizationKey)`

**For parameters**

* most of them are explained before
* `fluidState sth.` can only be `0` or `1` or `2` where `0` stands for `source`, `1` stands for `flowing`, and `2` stands for `any` 

***

## Methods From `FBTweaker`

### `List<String> addRecipe(...)`

The returned value `List<String>`, contains the recipe keys you just added.

* `addRecipe(ILiquidStack liquid, boolean isSource, ComplexOutput complexOutput)`
* `addRecipe(ILiquidStack liquid, ComplexOutput complexOutput)`

Specifically, `ComplexOutput` in this section refers to `com.tttsaurus.fluidintetweaker.common.api.behavior.ComplexOutput`.

***

### `ComplexOutputBuilder outputBuilder()`

It returns the builder for `ComplexOutput`. Here are some methods from `ComplexOutputBuilder`.
`ComplexOutput` is composed of several `BehaviorEvent`s. Call `done()` when finished adding `BehaviorEvent`s to get a `ComplexOutput`.

* `ComplexOutputBuilder addEvent(BehaviorEvent event)`
* `ComplexOutput done()`

***

### `BehaviorEventBuilder eventBuilder()`

It returns the builder for `BehaviorEvent`. Here are some methods from `BehaviorEventBuilder`. Call `done()` when finished adding conditions to get a `BehaviorEvent`.

**Only call one of the `create...` methods to create**

* `BehaviorEventBuilder createPotionEffectEvent(String id, int duration, int amplifier)`
* `BehaviorEventBuilder createEntityConversionEvent(String idFrom, String idTo)`
* `BehaviorEventBuilder createExtinguishFireEvent()`
* `BehaviorEventBuilder createSetFireEvent()`
* `BehaviorEventBuilder createSetSnowEvent()`
* `BehaviorEventBuilder createTeleportEvent(int xRange, int yRange)`
* `BehaviorEventBuilder createBreakSurroundingEvent(IIngredient ingredient)`
* `BehaviorEventBuilder addCondition(String className, Object[] params)`
* `BehaviorEvent done()`

**Available condition constructors**

* `ByChance(float probability)`

***

### `void autoAddJEIRecipe(boolean flag)`

It's on by default but you can turn it off so your recipes will not be displayed on jei then.

***

### `void addJEIRecipeWrapper(...)`

You can use this function to add jei-only recipes.

* addJEIRecipeWrapper(ILiquidStack liquid, int fluidState, ComplexOutput complexOutput)

***

## Example Script

```zenscript
import mods.fluidintetweaker.FITweaker;
import mods.fluidintetweaker.FBTweaker;

FITweaker.addJEIRecipeWrapper(<blockstate:minecraft:stone>, <liquid:hot_spring_water>, 2,
                    FITweaker.outputBuilder()
                    .addEvent(FITweaker.eventBuilder().createSpawnEntityItemEvent(<item:minecraft:diamond_ore>, 1).done())
                    .addEvent(FITweaker.eventBuilder().createSpawnEntityEvent("minecraft:zombie").addCondition("IsInitiatorAbove", []).addCondition("ByChance", [0.5f]).done())
                    .addEvent(FITweaker.eventBuilder().createExplosionEvent(1.0f, true).addCondition("FluidLevel", [1, 1]).done())
                    .done());

FITweaker.addRecipe(<liquid:redstone>, <liquid:ender>, 
                    FITweaker.outputBuilder()
                    .addEvent(FITweaker.eventBuilder().createSetFluidEvent(<liquid:ender>, true).done())
                    .done());

FBTweaker.autoAddJEIRecipe(false);
FBTweaker.addRecipe(<liquid:water>,
                    FBTweaker.outputBuilder()
                    .addEvent(FBTweaker.eventBuilder().createBreakSurroundingEvent(<ore:plankWood>).addCondition("ByChance", [0.2f]).done())
                    .addEvent(FBTweaker.eventBuilder().createEntityConversionEvent("minecraft:zombie", "minecraft:pig").addCondition("ByChance", [0.3f]).done())
                    .done());
FBTweaker.autoAddJEIRecipe(true);
```

***

# For v1.3.x

## Methods From `FITweaker`

### `List<String> addRecipe(...)`

The returned value, `List<String>`, which turns to a zs array in scripts, contains the recipe keys you just added.

* `addRecipe(ILiquidStack liquidInitiator, boolean isSourceA, ILiquidStack liquidSurrounding, boolean isSourceB, IBlock outputBlock, @Optional String extraInfoLocalizationKey)`
* `addRecipe(ILiquidStack liquidInitiator, boolean isSourceA, ILiquidStack liquidSurrounding, IBlock outputBlock, @Optional String extraInfoLocalizationKey)`
* `addRecipe(ILiquidStack liquidInitiator, ILiquidStack liquidSurrounding, IBlock outputBlock, @Optional String extraInfoLocalizationKey)`

* `addRecipe(ILiquidStack liquidInitiator, boolean isSourceA, IBlock blockSurrounding, IBlock outputBlock, @Optional String extraInfoLocalizationKey)`
* `addRecipe(ILiquidStack liquidInitiator, IBlock blockSurrounding, IBlock outputBlock, @Optional String extraInfoLocalizationKey)`

**For parameters**

* `isSourceA` determines whether `liquidInitiator` is a fluid source.
* `isSourceB` determines whether `liquidSurrounding` is a fluid source.
* `sth. Initiator` means that it always turns into an `outputBlock` when interacting, except the fluid above & fluid below case. To be more specific, in a fluid above & fluid below case, it's always that fluid below turns into a block.
* `sth. Surrounding` doesn't turn into an `outputBlock` when interacting, except the fluid above & fluid below case.
* if `isSource sth.` parameter is ignored in the function, that means it's automatically set to true & false.
* `extraInfoLocalizationKey` determines the extra info displayed in the jei recipe.

***

### `void removeAllRecipes()`

It doesn't remove the vanilla lava & water interaction.

* `removeAllRecipes()`

