*TBD: it would be best not to use 'target' and 'host' and 'VM'/'virtual machine' interchangeably if they mean the same thing; choose one term and use it consistently, or use distinct terms only when you mean to refer to distinct things. The API uses all three terms, and it's hard for me to distinguish whether or not they really refer to three different things or to different names for the same thing.*

One way to match targets to tasks is by means of target constraints. For example, your task may demand that it is the only task to be running on the host, or that it run on a host of a particular type, or that a certain set of tasks each runs in a different zone or on a different host.

You can decide whether to treat any of these constraints as a *hard* constraint (a simple boolean thumbs-up or thumbs-down) or as a *soft* constraint (a more nuanced measure of acceptability).

The constraint options that are built-in to Fenzo are the following:

* **Balanced Host Attribute Constraint:** schedules a set of tasks so that they are distributed evenly among types of hosts, where the type is determined by the value of a particular host attribute
* **Exclusive Host Constraint:** ensures that when a task is assigned to a target, it will be the only task assigned to that target
* **Host Attribute Value Constraint:** matches a task with a target that has a particular value for a particular target attribute
* **Unique Host Attribute Constraint:** schedules a set of tasks so that each task ends up on a target that has a different value for some target attribute that you specify

You may also implement your own constraints if none of these suit your needs.

*TBD: is stream locality accomplished with one of the above constraints or do you do it in some other way?*

# Evaluating a Constraint

*TBD: is this something the reader will ever do, or is evaluation always done internally by the scheduler?*

To evaluate whether a task is appropriate to be assigned to a target, according to the criteria of a particular constraint evaluator, call that evaluator&#8217;s <code>[evaluate()](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/ConstraintEvaluator.html#evaluate-com.netflix.fenzo.TaskRequest-com.netflix.fenzo.VirtualMachineCurrentState-com.netflix.fenzo.TaskTrackerState-)</code> function. You pass that function three parameters:

| **parameter**      | **description** |
|--------------------|-----------------|
| `taskRequest`      | a <code>[TaskRequest](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskRequest.html)</code> object that describes the task to be assigned |
| `targetVM`         | a <code>[VirtualMachineCurrentState](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/VirtualMachineCurrentState.html)</code> object that describes the target |
| `taskTrackerState` | a <code>[TaskTrackerState](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/TaskTrackerState.html)</code> object that describes the current state of task assignments in the system at large |

The function returns a <code>[Result](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/ConstraintEvaluator.Result.html)</code> object. This object has two methods that you can use to obtain the result of the constraint evaluation:

| **method**           | **description** |
|----------------------|-----------------|
| `isSuccessful()`     | returns `true` if the target satisfies the constraint, or `false` otherwise |
| `getFailureReason()` | returns a string that describes why the target did not satisfy the constraint (or an empty string of the target *did* satisfy the constraint) |

## Making a Constraint Soft

A `ConstraintEvaluator` by default implements a *hard* constraint, that is, one that either is or is not successful, with no middle ground.  However, you may want to include a constraint in a fitness calculation (see [[Scheduling Optimization Plugins]]), in which case you want the evaluation of the constraint expressed as a value on the 0.0&ndash;1.0 fitness scale.

In many cases, this conversion will merely map a constraint failure to 0.0 and a constraint success to 1.0 without any values in-between, but in some cases, such as with the Balanced Host Attribute Constraint described below, when you convert the constraint into a soft constraint this increases its precision considerably.

*TBD: Why does `BalancedHostAttrConstraint` implement its own `asSoftConstraint()` class method while for other constraints you have to reach outside the class to `AsSoftConstraint.asSoftConstraint()` for this functionality? Why don't all `ConstraintEvaluator`s have overridable `asSoftConstraint` methods built-in?*

*TBD: Add a reference to this section (and a summary) to the "Scheduling Optimization Plugins" page*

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

When this constraint evaluates a prospective host for a task, if any other task is either running on or assigned to that host, the constraint is not met. Only if the host has no tasks running on it and no tasks assigned to it is this constraint met.

Furthermore, this constraint does something no other constraint does: If a task with an exclusive host constraint is assigned to or running on a target, Fenzo will block any other tasks from being assigned to that target.

*TBD: is this a feature that you can build in to your custom constraints, or is it a one-off?*

## Host Attribute Value Constraint
This constraint matches a task with a target that has a particular value for a particular target attribute.

You pass the constructor for this constraint object two values: the name of the target attribute you want to match, and a function that, given a task ID, will return the value of this target attribute that marks a target as being appropriate for that task.

When this constraint evaluates a target to see if it is appropriate for a task, it calls that function and then checks the value it returns against the value of the attribute on the target. If they match, the constraint is met; otherwise (or if the target does not have such an attribute) the constraint is not met.

## Unique Host Attribute Constraint
This constraint schedules a set of tasks so that each task ends up on a target that has a different value for some target attribute that you specify (if you do not specify a target attribute, this constraint uses the host name as the target attribute).

When this constraint evaluates a target to see if it is appropriate for a task, it checks to see whether any of the task&#8217;s co-tasks have already been assigned to a target with the same value for the specified target attribute. If so (or if the target does not have such an attribute), the constraint fails; if not, it succeeds.

You could use this constraint, for example, to assign each task in a group of co-tasks to a different zone. You
would do this by choosing the `ZoneAttribute` as your specified target attribute when you instantiate this constraint. Note that if there are fewer zones than there are tasks you want to assign, this constraint will eventually evaluate a task as being unsuitable for *every* target and so that task will not be assigned at all.

If that behavior is undesirable, you can convert this constraint into a soft constraint and use it as part of a fitness calculation, rather than using it as a hard thumbs-up/thumbs-down regulator.

# Creating Your Own Constraint Variety

To create your own constraint variety, create an object that implements the `ConstraintEvaluator` interface and write its `evaluate()` method to evaluate your chosen constraint.

This method takes three attributes: a description of the task to be assigned, a description of a potential target virtual machine to host the task, and the current status of tasks and task assignments in the system at large. If you need more information than this, you may need to pass it in when your constraint object is constructed or obtain it in some other fashion.

Write your evaluation function to return a `Result` object that indicates whether the constraint was met or not.

If you want your constraint simply to map its hard success/failure to a soft 1.0/0.0 when it is converted into a soft constraint, the existing `AsSoftConstraint` converter will do this automatically. Otherwise, you will also need to create some additional function capable of returning a `VMTaskFitnessCalculator` (a soft constraint) that performs a more nuanced fitness calculation that matches your constraint.

# Making the Task Scheduler Aware of Your Constraints

*TBD: how do you make the scheduler aware of your constraints?*