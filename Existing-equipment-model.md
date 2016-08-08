RMS equipment model
====================

The current structure
---------------------

![](https://github.com/gilesbradshaw/RMS-thoughts/blob/master/pictures/Existing%20Equipment%20Model.png)

The table *EQ_Parameter* contains parameters for the system.

There is one parameter in this table for each actual parameter downloaded to the PLC parameters specify where they are downloaded to in the _EQ_PR_ControllerIndex_ field.

There can easily be multiple parameters for the same controller index  **??Whats to stop one download having multiple values for the same controller index??**

These parameters have types which can be 

1  Equipment

2  Recipe

3  Scheduler

Equipment parameters have values defined in the equipment model.  These are in table *EQ_Parameter_Value*.

Although there is a potentially one to many relation between *EQ_Parameter* and *EQ_Parametervalue* this is only ever used twice ie _almost all equipment parameters have only one value_.

**??What does it even mean for an equipment parameter to have two values??**

Equipment parameters are defined completely in the equipment model.  They do not depend on recipes.  The value for the X parameter in the Y unit procedure is always Z regardless of what recipe that unit procedure is used on.

Parameters are mapped to unit procedures operations and phases.  These Mappings are many to many.  This means that potentially one equipment parameter - with its value can be used by many different unit procedures, operations and phases.  And one unit procedure, operation or phase can use many parameters.

However one operation cannot have the same parameter mapped to it twice, nor can one phase or one unitprocedure.

Peter's proposal wrt equipment parameters
-----------------------------------------

Parameters effectively become parameter types, they no longer have values nor specify controller indexes

**??but where are values and controller indexes specified??**

values and controller indexes would now be specified in the mapping tables.  These could now contain the same parameter (type) more than once however controller indexes would be unique to an operation/unit procedure/phase.

What's the pros and cons of this?
--------------------------------



You would ensure that controller indexes are unique in operations/parameters and phases at the moment I dont think they are..

