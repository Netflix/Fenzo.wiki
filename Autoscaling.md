Fenzo regulates autoscaling in two ways:

1. by applying Fenzo’s resource shortfall evaluation to estimate resource needs based on the current task workload
2. by applying a set of rules specific to each autoscaling group that specify the minimum and maximum number of idle hosts to allow and the cooldown period between autoscaling actions in which other such actions are forbidden

# Shortfall Evaluation

It is difficult to anticipate a resource shortfall so that you can ensure there will be enough hosts up and running to be able to accept all of the incoming tasks. Fenzo implements a shortfall evaluator that autoscales a cluster up to respond to new tasks.

You may optionally disable shortfall evaluation by using the `.disableShortfallEvaluation()` builder method when you build your task scheduler (see [[Building Your Scheduler]]). If you do not disable it, it will operate independently from your custom autoscale rules and may initiate autoscale-up actions even within the cooldown period of those rules.

# Custom Autoscale Rules

You can set the autoscale rules for your task scheduler when you build it (see [[Building Your Scheduler]]), or afterwards, by means of task scheduler methods. You can also modify the autoscale rules in place on a task scheduler by means of those methods. (However, the only way to disable shortfall evaluation is in the task scheduler builder; you cannot disable shortfall evaluation in an already-established task scheduler.)

## Creating an Autoscale Rule

You define an autoscale rule by means of an object that implements the <code>[AutoScaleRule](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/AutoScaleRule.html)</code> interface. This interface consists of the following five methods:

| **method**                   | **returns** | **description** |
|------------------------------|-------------|-----------------|
| `getCoolDownSecs()`          | `long`      | *TBD: Does this regulate how often _this rule_ can cause a scale operation in _this group_, or how often a scale operation can be triggered by _any rule_ in _this group_, or by _this rule_ in _any group_, or by _any rule_ in _any group_?* |
| `getMaxIdleHostsToKeep()`    | `int`       | Return the maximum number of hosts in this autoscale group that Fenzo is to keep in idle readiness before it begins to scale down. |
| `getMinIdleHostsToKeep()`    | `int`       | Return the minimum number of hosts in this autoscale group that Fenzo is to keep in idle readiness before it begins to scale up. |
| `getRuleName()`              | `String`    | Return the value of the host attribute that defines this autoscale group, the attribute you set when you built your task scheduler by means of its builder&#8217;s `withAutoScaleByAttributeName()` method (see below). This name will be available to your autoscale callback by means of its <code>[AutoScaleAction](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/AutoScaleAction.html)</code>-implementing parameter. |
| `idleMachineTooSmall(lease)` | `boolean`   | This method is passed a <code>[VirtualMachineLease](http://netflix.github.io/Fenzo/fenzo-core/com/netflix/fenzo/VirtualMachineLease.html)</code> object that describes an unused host. Return `true` if that host has sufficient resources to be considered an idle but potentially-useful host; return `false` if that host will not be sufficient for the tasks assigned to this autoscale group and therefore should not be considered as one of the idle hosts. |

## Adding Rules to Your Task Scheduler at Build Time

To build a task scheduler with custom autoscale rules, call its builder methods as follows:

    myScheduler = new TaskScheduler.Builder()
                                   .withAutoScaleByAttributeName(someAttributeName)
                                   .withAutoScaleDowBalancedByAttributeName(TBD)
                                   .withAutoScalerMapHostnameAttributeName(TBD)
                                   .withAutoScaleRule(someRule)
                                   .withAutoScaleRule(anotherRule)
                                   .setAutoscalerCallback(TBD)
                                   ⋮
                                   .build();

The following table explains the task scheduler builder methods that concern autoscaling.

| **method** | **description** |
|------------|-----------------|
| `.withAutoScaleByAttributeName()` | Call this method to set which host attribute Fenzo will use to determine which autoscale rules apply to which hosts. Each unique value for this attribute will define a group of hosts that has its own autoscale rule. |
| `.withAutoScaleDowBalancedByAttributeName()` | Call this method to tell the autoscaler to try to maintain a balance of host varieties when it scales down a cluster. Pass the method a host attribute, and the autoscaler will attempt to scale down in such a way as to maintain a similar number of hosts with each value for that attribute. |
| `.withAutoScalerMapHostnameAttributeName()` | *TBD: I can't make heads or tales of this one* |
| `.withAutoScaleRule()` | Pass this method an object that implements the `AutoScaleRule` interface that describes an autoscale rule and the Fenzo autoscaler will apply this rule to the hosts to which it applies. You define which rule applies to which group of hosts by means of the rule&#8217;s `getRuleName()` method which returns the value of the host attribute you defined with `.withAutoScaleByAttributeName()` for all hosts in the group the rule applies to. |
| `.setAutoscalerCallback()` | *TBD: is this responsible for doing the autoscaling, or is it just a notification sort of thing* |