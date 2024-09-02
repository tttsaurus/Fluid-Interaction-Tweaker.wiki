Firstly

import mods.fluidintetweaker.event.CustomFluidInteractionEvent;

# CustomFluidInteractionEvent

CustomFluidInteractionEvent will be posted to Forge's EVENT_BUS when a fluid interaction is detected, and the output block will be placed after posting CustomFluidInteractionEvent since the placement is achieved by listening to CustomFluidInteractionEvent.

**Available Getters**

* IBlockState _liquidBlockStateBeforeInteraction_
* ILiquidDefinition _liquidBeforeInteraction_
* IWorld _world_
* IBlockState _blockState_
* IBlock _block_
* IBlockPos _position_
* int _x_
* int _y_
* int _z_
* boolean _canceled_

**Available Setters**

* boolean _canceled_

**Available Methods**

* void cancel()

# Example that prevents all fluid interactions

```
import mods.fluidintetweaker.event.CustomFluidInteractionEvent;
// since zenutils 1.16.0
import mods.zenutils.EventPriority;

events.register(function(event as CustomFluidInteractionEvent)
{
    event.cancel();

}, EventPriority.highest(), true);
// set the priority to the highest so it really cancels the event
```

By the way, the listening method below without using zenutils is also available.
```
events.onCustomFluidInteraction(function(event as CustomFluidInteractionEvent)
{

});
```
However, it's not capable of canceling the event successfully due to the priority reason.

# Example that spawns variant block by chance

In this case, flowing cobalt + water -> 70% stone & 30% cobalt ore.
```
import mods.fluidintetweaker.FITweaker;
import mods.fluidintetweaker.event.CustomFluidInteractionEvent;

FITweaker.addRecipe(<liquid:cobalt>, false, <liquid:water>, <item:minecraft:stone>.asBlock());
FITweaker.addRecipe(<liquid:cobalt>, true, <liquid:water>, <item:minecraft:obsidian>.asBlock());

events.onCustomFluidInteraction(function(event as CustomFluidInteractionEvent)
{
    var p = event.world.random.nextFloat(0, 1);
    // 30% chance to spawn a cobalt ore instead of the stone
    if (p < 0.3f)
    {
        if (event.block.definition.id == <item:minecraft:stone>.asBlock().definition.id)
        {
            event.world.setBlockState(<item:tconstruct:ore>.asBlock().definition.defaultState, event.position);
        }
    }
});
```