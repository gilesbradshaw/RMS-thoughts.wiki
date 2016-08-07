RMS equipment model
====================

The current structure
---------------------

![](https://github.com/gilesbradshaw/RMS-thoughts/blob/master/pictures/Existing%20Equipment%20Model.png)

The table *EQ_Parameter* contains parameters for the system.

There is one parameter in this table for each actual parameter downloaded to the PLC

These parameters have types which can be 

1  Equipment

2  Recipe

3  Scheduler

Equipment parameters have values defined in the equipment model.  These are in table *EQ_Parameter_Value*.

Although there is a potentially one to many relation between *EQ_Parameter* and *EQ_Parametervalue* this is only ever used twice ie _almost all equipment parameters have only one value_.

**??What does it even mean for an equipment parameter to have two values??**

Parameters are mapped to unit procedures operations and phases