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
// since zenutils 1.16.0
import mods.zenutils.EventPriority;

events.register(function(event as CustomFluidInteractionEvent)
{
    event.cancel();

}, EventPriority.highest(), true);
// set the priority to the highest so it really cancels the event
```

By the way, the listening method below without using zenutils is also available
```
events.onCustomFluidInteraction(function(event as CustomFluidInteractionEvent)
{

});
```
However, it's not capable of canceling the event successfully due to the priority reason