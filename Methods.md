Firstly

import mods.fluidintetweaker.FITweaker;

# Available Methods

## List\<String> addRecipe()

The returned value List\<String> contains the recipe keys you just added.

* addRecipe(ILiquidStack _liquidInitiator_, boolean _isSourceA_, ILiquidStack _liquidSurrounding_, boolean _isSourceB_, IBlock _outputBlock_);
* addRecipe(ILiquidStack _liquidInitiator_, boolean _isSourceA_, ILiquidStack _liquidSurrounding_, IBlock _outputBlock_)
* addRecipe(ILiquidStack _liquidInitiator_, ILiquidStack _liquidSurrounding_, IBlock _outputBlock_)

* addRecipe(ILiquidStack _liquidInitiator_, boolean _isSourceA_, IBlock _blockSurrounding_, IBlock _outputBlock_)
* addRecipe(ILiquidStack _liquidInitiator_, IBlock _blockSurrounding_, IBlock _outputBlock_)

**For parameters**

* _isSourceA_ determines whether _liquidInitiator_ is a fluid source.
* _isSourceB_ determines whether _liquidSurrounding_ is a fluid source.
* _sth. Initiator_ means that it always turns to an _outputBlock_ when interacting, except the fluid above & fluid below case. To be more specific, in a fluid above & fluid below case, it's always that fluid below turns to a block.
* _sth. Surrounding_ doesn't turn to an _outputBlock_ when interacting, except the fluid above & fluid below case.
* if _isSource_ parameter is ignored in the function, that means it's automatically set to true & false.

## void removeAllRecipes()

It doesn't remove the vanilla lava & water interaction.

* removeAllRecipes()


