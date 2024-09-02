Firstly

import mods.fluidintetweaker.event.CustomFluidInteractionEvent;

# Descriptions about CustomFluidInteractionEvent

CustomFluidInteractionEvent will be posted to Forge's EVENT_BUS when a fluid interaction is detected, and the output block will be placed after posting CustomFluidInteractionEvent since the placement is achieved by listening to CustomFluidInteractionEvent.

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