The equipment model divides the equipment into units units can run unit procedures, operations and phases.  The equipment model relates parameters to these.  Parameters are downloaded to the PLC when a recipe is run.

The current structure
=====================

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
=========================================

Parameters effectively become parameter types, they no longer have values nor specify controller indexes

**??but where are values and controller indexes specified??**

values and controller indexes would now be specified in the mapping tables.  These could now contain the same parameter (type) more than once however controller indexes would be unique to an operation/unit procedure/phase.

What's the pros and cons of this?
=================================

## pros

You would ensure that controller indexes are unique in operations  unitprocedures and phases at the moment I don't think they are..

You'd have a much smaller parameters table

You'd lose the parameter_values table (however see below)

## cons

You'd lose the opportunity of changing a property of a parameter (eq value/controllerindex) and having it change in multiple phases, operations unitprocedures

new design (operation unit procedure and phase tables not shown for simplicity)

![](https://github.com/gilesbradshaw/RMS-thoughts/blob/master/pictures/New%20equipment%20model.png?raw=true)

Common values
=============

If it is a requirement that we can change one parameter value and update multiple unit procedures/ operations and phases then we could have another table of values.  For example one value could be 'boiling point' and set to 100.  A mapping could then refer to this for it's value.  Hence we could change the boiling point to 101 and have it change in multiple locations.

The tables would now look something like this..

![](https://github.com/gilesbradshaw/RMS-thoughts/blob/master/pictures/Equipment%20model%20with%20common%20values.png?raw=true)

No parameter table
==================

could we remove the parameter table completely like this...

![](https://github.com/gilesbradshaw/RMS-thoughts/blob/master/pictures/equipment%20model%20without%20parameters.png?raw=true)

