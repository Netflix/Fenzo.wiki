*TBD: it would be best not to use 'target' and 'host' and 'VM'/'virtual machine' interchangeably if they mean the same thing; choose one term and use it consistently, or use distinct terms only when you mean to refer to distinct things. The API uses all three terms, and it's hard for me to distinguish whether or not they really refer to three different things or to different names for the same thing.*

One way to match targets to tasks is by means of target constraints. For example, your task may demand that it is the only task to be running on the host, or that it run on a host of a particular type, or that a certain set of tasks each runs in a different zone or on a different host.

You can decide whether to treat any of these constraints as a *hard* constraint (a simple boolean thumbs-up or thumbs-down) or as a *soft* constraint (a more nuanced measure of acceptability).

The constraint options that are built-in to Fenzo are the following:

* **Balanced Host Attribute Constraint:** schedules a set of tasks so that they are distributed evenly among types of hosts, where the type is determined by the value of a particular host attribute
* **Exclusive Host Constraint:** ensures that when a task is assigned to a target, it will be the only task assigned to that target
* **Host Attribute Value Constraint:** matches a task with a target that has a particular value for a particular target attribute
* **Unique Host Attribute Constraint:** schedules a set of tasks so that each task ends up on a target that has a different value for some target attribute that you specify

You may also implement your own constraints if none of these suit your needs.

*TBD: how do you establish the set of target attributes you're interested in learning about?*

*TBD: is stream locality accomplished with one of the above constraints or do you do it in some other way?*

# Fenzo&#8217; Built-In Constraint Options

*TBD: explain co-tasks (or maybe do this in a subsection just for the BHAC and UHAC constraints), describe the coTasksGetter (takes a task id, returns a Set of Strings, probably also task IDs)*

## Balanced Host Attribute Constraint:
This constraint schedules a set of tasks so that they are distributed evenly among types of hosts, where the type is determined by the value of a particular host attribute.

You decide which host attribute Fenzo will use to categorize hosts into groups when you construct the constraint.

*TBD: describe 'expectedValues' constructor param*

The `evaluate()` method of this constraint class looks at the current distribution of co-tasks among targets to see how &ldquo;balanced&rdquo; they are. A distribution is perfectly balanced if every co-task is on a target with a different type (meaning it has a different value for the target attribute you chose when you constructed the Balanced Host Attribute Constraint). A distribution may still be balanced if some co-tasks are on targets with the same type, if there is no way to distribute the tasks in a way that maintains perfect balance. But this constraint attempts to minimize the difference between the number of co-tasks running on the target type with the *most* co-tasks running on it and the number of co-tasks running on the target type with the *least* co-tasks on it.

The following table will help to illustrate this. It illustrates three scenarios, showing the initial distribution of tasks among target types and what that distribution would be if a new task were added to a &ldquo;blue&rdquo; target:

<table>
 <thead>
  <tr><th rowspan="2">host group</th><th colspan="2">Scenario 1</th><th colspan="2">Scenario 2</th><th colspan="2">Scenario 3</th></tr>
  <tr><th>before</th><th>after</th><th>before</th><th>after</th><th>before</th><th>after</th></tr>
 </thead>
 <tfoot>
  <tr><th>balance:</th><td>balanced</td><td>balanced</td><td>balanced</td><td>unbalanced</td><td>unbalanced</td><td>unbalanced</td></tr>
  <tr><th>evaluation:</th><td colspan="2">success</td><td colspan="2">failure</td><td colspan="2">success</td></tr>
 </tfoot>
 <tbody>
  <tr><th>red  </th><td>1</td><td>1</td><td>1</td><td>1</td><td>3</td><td>3</td></tr>
  <tr><th>green</th><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td><td>1</td></tr>
  <tr><th>blue </th><td>1</td><td>2</td><td>2</td><td>3</td><td>2</td><td>3</td></tr>
 </tbody>
</table>

The third scenario requires some explanation. Although the end state after adding another task to a host of the &ldquo;blue&rdquo; type is unbalanced, and although it would be more balanced to add the task to the &ldquo;green&rdquo; group (indeed, this would throw the system back into balance), adding the task to the &ldquo;blue&rdquo; group does not make the system as a whole any *more* unbalanced than it was already. That is to say, the difference between the number of co-tasks on the host with the most such tasks and the number on the host with the least does not change, so the proposed assignment does not further unbalance the system, and so this constraint is not violated.

Note, however, that if you convert this constraint into a *soft* constraint, it becomes more intelligent in situations like these. As a soft constraint, the Balanced Host Attribute Constraint weighs how close a host group would be to having the average number of tasks if a new task were assigned to it. The actual fitness calculation is approximately this:

> `avg` = ⌈(total number of tasks assigned to all groups + 1 for the new task)÷(total number of groups)⌉<br />
> fitness = [(`avg`)&minus;(number of tasks currently assigned to the prospective group)]÷(`avg`)<br />
> (or 0.0 if the number of tasks currently assigned to the prospective group exceeds `avg`)

In Scenario 3 above, this calculation would result in the following fitness values, with the &ldquo;green&rdquo; group showing the highest fitness for the new task:

| *host group* | *tasks currently assigned* | *fitness* |
|--------------|----------------------------|-----------|
| red          | 3 | (3&minus;3)÷3&nbsp;=&nbsp;0.0 |
| green        | 1 | (3&minus;1)÷3&nbsp;≈&nbsp;0.67 |
| blue         | 2 | (3&minus;2)÷3&nbsp;≈&nbsp;0.33 |
|              | avg = ⌈(3+1+2+1)÷3⌉&nbsp;=&nbsp;3 | |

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