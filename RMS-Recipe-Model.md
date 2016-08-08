A recipe consists of a number of unit procedures which are run to produce a product.  

Unit procedures contain operations which contain phases.

The equipment parameters for these are defined in the equipment model and do not vary between recipes.

However the equipment model also contains recipe and scheduler parameters - these will get defined in the recipe.

Unit procedures are associated with a unit class.  Recipes can be run on any unit belonging to the unit classes defined for it.

In the recipe equipment parameters can be standard across all possible units.  However exceptions can also be defined.  These give specific values for individual units.

Current structure
=================

![](https://github.com/gilesbradshaw/RMS-thoughts/blob/master/pictures/Existing%20recipe%20model.png?raw=true)

**There is a one to many relation between rc_parameter and rc_parametervalue** this appears to be redundant - it is meaningless for one parameter to have multiple values.

Recipe parameters are not shared between multiple recipes ie updating one does not update those in other recipes.

Peter's Proposal
================

As for the equipment model the actual values for the parameters are now specified in the mappings tables we lose the common parameters table (this really corresponds to the final option for the equipment model with no parameters table at all.

The mappings tables now have related tables for exceptions (i've not shown the one for phases)

![](https://github.com/gilesbradshaw/RMS-thoughts/blob/master/pictures/New%20recipe%20model.png?raw=true)