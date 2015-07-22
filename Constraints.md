One way to match targets to tasks is by means of target constraints. For example, your task may demand that it is the only task to be running on the host, or that it run on a host of a particular type, or that a certain set of tasks each runs in a different zone or on a different host.

You can decide whether to treat any of these constraints as a *hard* constraint (a simple boolean thumbs-up or thumbs-down) or as a *soft* constraint (a more nuanced measure of acceptability).

The constraint options that are built-in to Fenzo are the following:

* **Balanced Host Attribute Constraint:** schedules a set of tasks so that they are distributed evenly among types of hosts, where the type is determined by the values of particular host attributes
* **Exclusive Host Constraint:** ensures that when a task is assigned to a target, it will be the only task assigned to that target
* **Host Attribute Value Constraint:** matches a task with a target that has a particular value for a particular target attribute
* **Unique Host Attribute Constraint:** schedules a set of tasks so that each task ends up on a target that has a different value for some target attribute that you specify

You may also implement your own constraints if none of these suit your needs.

*TBD: how do you establish the set of target attributes you're interested in learning about?*

*TBD: is stream locality accomplished with one of the above constraints or do you do it in some other way?*

# Fenzo&#8217; Built-In Constraint Options

## Balanced Host Attribute Constraint:
This constraint schedules a set of tasks so that they are distributed evenly among types of hosts, where the type is determined by the values of particular host attributes.

*TBD*

## Exclusive Host Constraint
This constraint ensures that when a task is assigned to a target, it will be the only task assigned to that target.

*TBD*

## Host Attribute Value Constraint
This constraint matches a task with a target that has a particular value for a particular target attribute.

*TBD*

## Unique Host Attribute Constraint
This constraint schedules a set of tasks so that each task ends up on a target that has a different value for some target attribute that you specify.

*TBD*

# Creating Your Own Constraint Variety

*TBD*

# Evaluating a Constraint

*TBD: explain `evaluate()` method, `Result` object*

## Making a Constraint Soft

A `ConstraintEvaluator` by default implements a *hard* constraint, that is, one that either is or is not met, with no middle ground.  However, you may want to include a constraint in a fitness calculation (see [[Scheduling Optimization Plugins]]), in which case you want the evaluation of the constraint expressed as a value on the 0.0&ndash;1.0 fitness scale.

*TBD: Why does `BalancedHostAttrConstraint` implement its own `asSoftConstraint()` class method while for other constraints you have to reach outside the class to `AsSoftConstraint.asSotConstraint()` for this functionality?*

*TBD: Add a reference to this section (and a summary) to the "Scheduling Optimization Plugins" page*

# Making the Task Scheduler Aware of Your Constraints

*TBD: how do you make the scheduler aware of your constraints?*
