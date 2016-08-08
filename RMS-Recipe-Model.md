A recipe consists of a number of unit procedures which are run to produce a product.  

Unit procedures contain operations which contain phases.

The equipment parameters for these are defined in the equipment model and do not vary between recipes.

However the equipment model also contains recipe and scheduler parameters - these will get defined in the recipe.

Unit procedures are associated with a unit class.  Recipes can be run on any unit belonging to the unit classes defined for it.

In the recipe equipment parameters can be standard across all possible units.  However exceptions can also be defined.  These give specific values for individual units.

Current structure
=================

![](https://github.com/gilesbradshaw/RMS-thoughts/blob/master/pictures/Existing%20recipe%20model.png?raw=true)
